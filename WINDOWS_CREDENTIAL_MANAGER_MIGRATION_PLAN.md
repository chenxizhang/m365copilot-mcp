# Windows Credential Manager 迁移计划

## 目标
将 M365 Copilot MCP Server 的凭据存储从 DPAPI 文件系统迁移到 Windows Credential Manager，提升安全性。

## 关键改进
1. **消除文件系统风险**: Token 不再以文件形式存储
2. **防止跨机器复制**: Credential Manager 条目与机器绑定
3. **系统级安全**: 利用 Windows 原生的凭据保护机制
4. **跨平台兼容**: 通过 keytar 实现统一接口（Windows/macOS/Linux）

---

## 技术方案

### 1. 核心库选择

#### keytar vs 其他方案
| 库 | 优势 | 劣势 | 推荐 |
|----|------|------|------|
| **keytar** (原始) | 成熟稳定，Atom/VS Code 使用 | 维护不活跃 | ⭐⭐⭐ |
| **@postman/final-node-keytar** | Postman 维护，持续更新 | Fork 版本 | ⭐⭐⭐⭐⭐ |
| **WindowsCredentialManager** | 纯 Windows | 不跨平台 | ⭐⭐ |
| **node-credential-vault** | 专注 Windows | 社区小 | ⭐ |

**最终选择**: `@postman/final-node-keytar` ✅
- 理由: Postman 持续维护，跨平台支持，API 稳定

### 2. 存储架构设计

#### 凭据分类与存储策略

```typescript
// Credential Manager 中的存储结构
Service Name: "m365-copilot-mcp"
Account Name (Key) | Value | 说明
-------------------|-------|------
auth-record        | JSON  | 序列化的 AuthenticationRecord
token-cache        | JSON  | 加密的 token cache
last-access-time   | ISO8601 | 最后访问时间（用于闲置超时）
machine-id         | SHA256 | 机器指纹（用于绑定验证）
```

#### 数据格式

```typescript
// AuthenticationRecord 存储格式
interface StoredAuthRecord {
  version: "1.0";
  timestamp: string; // ISO8601
  machineId: string; // 机器指纹
  data: string; // 序列化的 AuthenticationRecord
}

// Token Cache 存储格式
interface StoredTokenCache {
  version: "1.0";
  timestamp: string;
  machineId: string;
  tokens: Array<{
    scopeKey: string;
    token: string;
    expiresAt: number;
  }>;
}
```

---

## 实施步骤

### Phase 1: 准备工作 (1-2天)

#### 1.1 安装依赖
```bash
npm install @postman/final-node-keytar --save
npm install @types/keytar --save-dev
```

#### 1.2 创建工具模块
新建文件: `src/utils/credentialStore.ts`
- 功能: 封装 keytar API
- 提供统一的存储/读取/删除接口
- 实现错误处理和降级策略

#### 1.3 创建安全模块
新建文件: `src/utils/security.ts`
- 机器指纹生成
- 数据完整性验证
- 闲置超时检查

### Phase 2: 核心实现 (2-3天)

#### 2.1 实现 credentialStore.ts
```typescript
/**
 * Windows Credential Manager 存储层
 * 使用 keytar 库访问系统原生凭据存储
 */

import * as keytar from '@postman/final-node-keytar';
import { info, warn, error as logError } from './logger.js';
import { getMachineFingerprint } from './security.js';

const SERVICE_NAME = 'm365-copilot-mcp';

export interface SecureStorageValue {
  version: string;
  timestamp: string;
  machineId: string;
  data: string;
}

/**
 * 保存凭据到 Credential Manager
 */
export async function setCredential(key: string, value: any): Promise<void> {
  try {
    const secureValue: SecureStorageValue = {
      version: '1.0',
      timestamp: new Date().toISOString(),
      machineId: getMachineFingerprint(),
      data: JSON.stringify(value),
    };

    await keytar.setPassword(SERVICE_NAME, key, JSON.stringify(secureValue));
    info(`Credential saved to Windows Credential Manager`, { key });
  } catch (error) {
    logError('Failed to save credential', error);
    throw new Error(`Failed to save credential: ${key}`);
  }
}

/**
 * 从 Credential Manager 读取凭据
 */
export async function getCredential(key: string): Promise<any | null> {
  try {
    const rawValue = await keytar.getPassword(SERVICE_NAME, key);
    if (!rawValue) {
      return null;
    }

    const secureValue: SecureStorageValue = JSON.parse(rawValue);

    // 验证机器指纹
    const currentMachineId = getMachineFingerprint();
    if (secureValue.machineId !== currentMachineId) {
      warn('Machine fingerprint mismatch - possible credential theft attempt', {
        key,
        expected: currentMachineId,
        actual: secureValue.machineId,
      });
      throw new Error('Credential binding validation failed');
    }

    return JSON.parse(secureValue.data);
  } catch (error) {
    logError('Failed to get credential', error);
    return null;
  }
}

/**
 * 删除凭据
 */
export async function deleteCredential(key: string): Promise<boolean> {
  try {
    const result = await keytar.deletePassword(SERVICE_NAME, key);
    info(`Credential deleted from Windows Credential Manager`, { key, success: result });
    return result;
  } catch (error) {
    logError('Failed to delete credential', error);
    return false;
  }
}

/**
 * 清除所有凭据
 */
export async function clearAllCredentials(): Promise<void> {
  const keys = ['auth-record', 'token-cache', 'last-access-time', 'machine-id'];
  for (const key of keys) {
    await deleteCredential(key);
  }
  info('All credentials cleared from Windows Credential Manager');
}
```

#### 2.2 实现 security.ts
```typescript
/**
 * 安全工具模块
 */

import * as os from 'os';
import * as crypto from 'crypto';

/**
 * 生成机器指纹（用于 token 绑定）
 */
export function getMachineFingerprint(): string {
  const components = [
    os.hostname(),
    os.platform(),
    os.arch(),
    os.cpus()[0]?.model || '',
    // Windows 特定：可以添加更多硬件信息
  ];

  return crypto
    .createHash('sha256')
    .update(components.join('|'))
    .digest('hex');
}

/**
 * 检查闲置超时
 */
export function isSessionIdle(lastAccessTime: number, timeoutMs: number): boolean {
  return Date.now() - lastAccessTime > timeoutMs;
}

/**
 * 生成安全的随机 token
 */
export function generateSecureToken(length: number = 32): string {
  return crypto.randomBytes(length).toString('hex');
}
```

#### 2.3 修改 auth/identity.ts

**关键改动点：**
1. 移除文件系统操作（getAuthRecordPath, loadAuthRecord, saveAuthRecord）
2. 使用 credentialStore 替代文件操作
3. 禁用 tokenCachePersistenceOptions
4. 手动管理 token 缓存到 Credential Manager
5. 添加机器绑定验证
6. 添加闲置超时逻辑

```typescript
// 示例代码片段
import { getCredential, setCredential, deleteCredential, clearAllCredentials } from '../utils/credentialStore.js';
import { getMachineFingerprint, isSessionIdle } from '../utils/security.js';

export class AuthenticationManager {
  // ... 现有代码 ...

  // 移除: getAuthRecordPath(), loadAuthRecord(), saveAuthRecord()

  /**
   * 从 Windows Credential Manager 加载 AuthenticationRecord
   */
  private async loadAuthRecordFromCredentialManager(): Promise<AuthenticationRecord | null> {
    try {
      const data = await getCredential('auth-record');
      if (!data) {
        return null;
      }

      this.authRecord = deserializeAuthenticationRecord(data);
      info('Loaded authentication record from Windows Credential Manager');
      return this.authRecord;
    } catch (error) {
      logError('Failed to load authentication record', error);
      return null;
    }
  }

  /**
   * 保存 AuthenticationRecord 到 Windows Credential Manager
   */
  private async saveAuthRecordToCredentialManager(authRecord: AuthenticationRecord): Promise<void> {
    try {
      const serialized = serializeAuthenticationRecord(authRecord);
      await setCredential('auth-record', serialized);
      this.authRecord = authRecord;
      info('Saved authentication record to Windows Credential Manager');
    } catch (error) {
      logError('Failed to save authentication record', error);
      throw error;
    }
  }

  /**
   * 初始化凭据（不使用文件系统持久化）
   */
  public async initialize(): Promise<void> {
    const { tenantId, clientId, authMethod } = this.config;

    info('Initializing authentication', { authMethod });

    try {
      if (!tenantId || !clientId) {
        throw new ConfigurationError(
          'Missing required Azure AD configuration for InteractiveBrowser auth',
          { hasTenantId: !!tenantId, hasClientId: !!clientId }
        );
      }

      // 从 Credential Manager 加载 AuthenticationRecord
      const authRecord = await this.loadAuthRecordFromCredentialManager();
      if (authRecord) {
        info('Found existing authentication record in Credential Manager');
      }

      const redirectUri = this.getRedirectUri();

      // 🔥 关键改动：禁用文件系统持久化
      this.credential = new InteractiveBrowserCredential({
        tenantId,
        clientId,
        redirectUri,
        authenticationRecord: authRecord || undefined,
        // ❌ 移除 tokenCachePersistenceOptions
        // 我们将自己管理 token 存储
      });

      info('Initialized InteractiveBrowserCredential (using Credential Manager)', { redirectUri });
    } catch (error) {
      logError('Failed to initialize authentication', error);
      throw error;
    }
  }

  /**
   * 保存 token 到 Credential Manager
   */
  private async saveTokenCacheToCredentialManager(): Promise<void> {
    try {
      const cacheData = Array.from(this.tokenCache.entries()).map(([key, value]) => ({
        scopeKey: key,
        token: value.token.token,
        expiresAt: value.expiresAt,
      }));

      await setCredential('token-cache', cacheData);
      await setCredential('last-access-time', Date.now());
      info('Saved token cache to Windows Credential Manager');
    } catch (error) {
      logError('Failed to save token cache', error);
    }
  }

  /**
   * 从 Credential Manager 加载 token
   */
  private async loadTokenCacheFromCredentialManager(): Promise<void> {
    try {
      const cacheData = await getCredential('token-cache');
      if (!cacheData || !Array.isArray(cacheData)) {
        return;
      }

      // 检查闲置超时（30分钟）
      const lastAccessTime = await getCredential('last-access-time');
      if (lastAccessTime && isSessionIdle(lastAccessTime, 30 * 60 * 1000)) {
        info('Session idle timeout - clearing cache');
        await this.clearCache();
        return;
      }

      // 恢复 token 缓存
      this.tokenCache.clear();
      for (const item of cacheData) {
        this.tokenCache.set(item.scopeKey, {
          token: { token: item.token, expiresOnTimestamp: item.expiresAt },
          expiresAt: item.expiresAt,
        });
      }

      info('Loaded token cache from Windows Credential Manager', { tokenCount: cacheData.length });
    } catch (error) {
      logError('Failed to load token cache', error);
    }
  }

  /**
   * 获取访问令牌（带闲置超时检查）
   */
  public async getAccessToken(scopes: string[]): Promise<string> {
    if (!this.credential) {
      throw new AuthenticationError('Authentication not initialized. Call initialize() first.');
    }

    // 从 Credential Manager 加载缓存（如果还没加载）
    if (this.tokenCache.size === 0) {
      await this.loadTokenCacheFromCredentialManager();
    }

    const scopeKey = scopes.join(',');

    // 检查缓存
    const cached = this.tokenCache.get(scopeKey);
    if (cached && cached.expiresAt > Date.now() + 5 * 60 * 1000) {
      info('Using cached access token', { scopes });
      await setCredential('last-access-time', Date.now()); // 更新访问时间
      return cached.token.token;
    }

    try {
      info('Requesting new access token from Azure AD...', { scopes });
      const tokenResponse = await this.credential.getToken(scopes);

      if (!tokenResponse) {
        throw new AuthenticationError('Failed to obtain access token');
      }

      // 缓存 token
      this.tokenCache.set(scopeKey, {
        token: tokenResponse,
        expiresAt: tokenResponse.expiresOnTimestamp,
      });

      // 💾 保存到 Credential Manager
      await this.saveTokenCacheToCredentialManager();

      info('✓ Access token obtained and saved to Credential Manager', {
        scopes,
        expiresAt: new Date(tokenResponse.expiresOnTimestamp).toISOString(),
      });

      return tokenResponse.token;
    } catch (error) {
      const errorMsg = error instanceof Error ? error.message : String(error);
      logError('✗ Failed to get access token', error);
      throw new AuthenticationError(`Failed to obtain access token: ${errorMsg}`, { scopes });
    }
  }

  /**
   * 清除缓存（内存和 Credential Manager）
   */
  public async clearCache(): Promise<void> {
    info('Clearing token cache from memory and Credential Manager');
    this.tokenCache.clear();
    await deleteCredential('token-cache');
    await deleteCredential('last-access-time');
  }
}

/**
 * 登出函数（新版本）
 */
export async function logout(): Promise<void> {
  try {
    info('Starting logout process');

    // 清除所有凭据
    await clearAllCredentials();

    // 重置管理器
    resetAuthManager();

    info('Logout completed successfully - all credentials removed from Credential Manager');
  } catch (error) {
    logError('Error during logout', error);
    throw new AuthenticationError('Failed to logout', { error });
  }
}
```

### Phase 3: 数据迁移 (1天)

#### 3.1 创建迁移脚本
新建文件: `src/utils/migrate.ts`

```typescript
/**
 * 从文件系统迁移到 Windows Credential Manager
 * 一次性迁移脚本
 */

import * as fs from 'fs';
import * as path from 'path';
import * as os from 'os';
import { setCredential } from './credentialStore.js';
import { deserializeAuthenticationRecord } from '@azure/identity';
import { info, warn } from './logger.js';

export async function migrateFromFileSystem(): Promise<boolean> {
  try {
    const homeDir = os.homedir();
    const authRecordPath = path.join(homeDir, '.IdentityService', 'm365-copilot-mcp-auth.json');

    // 检查旧文件是否存在
    if (!fs.existsSync(authRecordPath)) {
      info('No existing auth record file to migrate');
      return false;
    }

    info('Found existing auth record - starting migration');

    // 读取旧文件
    const oldData = fs.readFileSync(authRecordPath, 'utf-8');
    const authRecord = deserializeAuthenticationRecord(oldData);

    // 保存到 Credential Manager
    const serialized = serializeAuthenticationRecord(authRecord);
    await setCredential('auth-record', serialized);

    // 备份旧文件
    const backupPath = authRecordPath + '.backup';
    fs.renameSync(authRecordPath, backupPath);

    info('Migration completed successfully', { backupPath });
    return true;
  } catch (error) {
    warn('Migration failed - will continue with fresh authentication', error);
    return false;
  }
}
```

#### 3.2 在服务器启动时执行迁移
修改 `src/index.ts`:

```typescript
import { migrateFromFileSystem } from './utils/migrate.js';

async function main() {
  // 执行一次性迁移
  if (process.platform === 'win32') {
    await migrateFromFileSystem();
  }

  // 启动服务器
  const transport = new StdioServerTransport();
  await server.connect(transport);
  info('M365 Copilot MCP Server running with Credential Manager storage');
}
```

### Phase 4: 测试验证 (2天)

#### 4.1 单元测试清单
```
✅ credentialStore.ts
  - setCredential 成功
  - getCredential 成功
  - deleteCredential 成功
  - 机器指纹验证失败场景

✅ security.ts
  - getMachineFingerprint 一致性
  - isSessionIdle 超时检测

✅ auth/identity.ts
  - 初始化流程
  - Token 获取和缓存
  - 闲置超时逻辑
  - 登出清理
```

#### 4.2 集成测试清单
```
✅ 完整认证流程
  1. 首次登录
  2. Token 保存到 Credential Manager
  3. 重启服务器
  4. 无需重新登录（静默认证）

✅ 安全测试
  1. 复制凭据到另一台机器 → 应该失败
  2. 修改机器指纹 → 应该失败
  3. 闲置30分钟 → 应该清除缓存

✅ 降级测试
  1. Credential Manager 不可用 → 应该优雅失败
  2. keytar 加载失败 → 应该提示错误
```

#### 4.3 手动验证步骤
```powershell
# 1. 检查 Windows Credential Manager
cmdkey /list | findstr "m365-copilot-mcp"

# 2. 查看具体凭据
# 打开：控制面板 → 凭据管理器 → Windows 凭据
# 应该看到：通用凭据 → m365-copilot-mcp:auth-record

# 3. 验证跨机器保护
# 复制凭据到另一台机器，应该无法使用
```

### Phase 5: 文档更新 (1天)

#### 5.1 更新 README.md
```markdown
## Security & Privacy

**Enhanced Security with Windows Credential Manager**

The MCP server now uses Windows Credential Manager for secure credential storage:
- ✅ No credential files on disk
- ✅ Credentials bound to your machine (prevents unauthorized copying)
- ✅ System-level encryption and protection
- ✅ Automatic idle timeout (30 minutes of inactivity)

**Cross-Platform Support:**
- Windows: Windows Credential Manager
- macOS: macOS Keychain
- Linux: libsecret (GNOME Keyring / KWallet)
```

#### 5.2 更新 CLAUDE.md
```markdown
### Stage 9: Credential Manager Migration (COMPLETED)

Completed features:
- Migrated from DPAPI file storage to Windows Credential Manager
- Implemented machine binding for credential theft prevention
- Added idle timeout mechanism (30 minutes)
- Zero credential files on disk
- Cross-platform secure storage via keytar

**Security Improvements:**
- Credentials stored in OS-native secure storage (not files)
- Machine fingerprint validation on every token access
- Automatic session timeout after 30 minutes of inactivity
- Cannot copy credentials between machines
```

---

## 风险评估与缓解

### 风险1: keytar 编译问题
**风险等级**: 🟡 中等
**描述**: keytar 是原生模块，需要编译
**缓解措施**:
- 使用 @postman/final-node-keytar（提供预编译二进制）
- 在 CI/CD 中测试多个 Node.js 版本
- 提供降级到文件系统的选项（可配置）

### 风险2: 跨平台兼容性
**风险等级**: 🟡 中等
**描述**: Linux 环境可能没有 libsecret
**缓解措施**:
- 在文档中说明 Linux 依赖要求
- 提供 Docker 环境测试
- 实现优雅降级

### 风险3: 向后兼容性
**风险等级**: 🟢 低
**描述**: 现有用户的凭据需要迁移
**缓解措施**:
- 实现自动迁移脚本 (migrate.ts)
- 保留旧文件作为备份
- 在文档中说明迁移过程

### 风险4: Credential Manager 容量限制
**风险等级**: 🟢 低
**描述**: Windows Credential Manager 有条目数量限制
**缓解措施**:
- 只存储必要的凭据（4个条目）
- 远低于系统限制（数千个条目）

---

## 时间线估算

| 阶段 | 任务 | 预计时间 | 依赖 |
|------|------|----------|------|
| Phase 1 | 依赖安装和模块创建 | 1-2天 | - |
| Phase 2 | 核心功能实现 | 2-3天 | Phase 1 |
| Phase 3 | 数据迁移逻辑 | 1天 | Phase 2 |
| Phase 4 | 测试验证 | 2天 | Phase 3 |
| Phase 5 | 文档更新 | 1天 | Phase 4 |
| **总计** | | **7-9天** | |

---

## 成功标准

✅ **功能完整性**
- [ ] 所有凭据存储在 Credential Manager
- [ ] 不再有文件系统存储
- [ ] Token 自动缓存和刷新工作正常
- [ ] 登出完全清除凭据

✅ **安全性**
- [ ] 机器绑定验证工作正常
- [ ] 跨机器复制凭据无法使用
- [ ] 闲置超时正常触发
- [ ] 没有明文凭据泄露

✅ **兼容性**
- [ ] Windows 10/11 正常工作
- [ ] macOS 正常工作
- [ ] Linux (Ubuntu) 正常工作
- [ ] 现有用户可以无缝迁移

✅ **可维护性**
- [ ] 代码模块化清晰
- [ ] 错误处理完善
- [ ] 日志记录详细
- [ ] 文档完整更新

---

## 下一步行动

### 立即开始 (今天)
1. ✅ 创建这个规划文档
2. ⏳ 等待你的批准确认
3. ⏳ 安装 @postman/final-node-keytar

### 批准后 (第1天)
1. 创建 `src/utils/credentialStore.ts`
2. 创建 `src/utils/security.ts`
3. 编写基础测试

### 后续 (第2-9天)
按照上述 Phase 2-5 执行

---

## 参考资料

- [keytar GitHub Repository](https://github.com/atom/node-keytar)
- [@postman/final-node-keytar npm](https://www.npmjs.com/package/@postman/final-node-keytar)
- [Keytar API Examples](https://snyk.io/advisor/npm-package/keytar/example)
- [Windows Credential Manager API](https://docs.microsoft.com/en-us/windows/win32/secauthn/credential-manager)
- [Azure Identity Cache Persistence](https://learn.microsoft.com/en-us/javascript/api/overview/azure/identity-cache-persistence-readme)

---

## 问题与答案

**Q: 为什么不直接使用 @azure/identity-cache-persistence？**
A: 因为它在 Windows 上使用 DPAPI 文件，而不是 Credential Manager API。文件仍然可以被复制，存在安全风险。

**Q: 如果 keytar 编译失败怎么办？**
A: 使用 @postman/final-node-keytar，它提供预编译二进制。如果仍然失败，可以降级到文件系统存储（需要用户明确启用）。

**Q: 这会影响性能吗？**
A: Credential Manager 访问速度非常快（毫秒级），对性能影响可以忽略不计。我们还有内存缓存层。

**Q: 现有用户需要做什么？**
A: 什么都不用做。迁移脚本会自动运行，现有凭据会自动迁移到 Credential Manager。
