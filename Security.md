# 安全架构

Zephyr 将安全性作为核心设计原则，实施了多层纵深防御策略。

## 安全层级总览

```
┌─────────────────────────────────────────┐
│           前端 (JavaScript)              │
│  CSP 策略 · 无 eval · XSS 防护          │
├─────────────────────────────────────────┤
│           Tauri 框架层                    │
│  最小权限 · 无 Shell/FS/HTTP 权限        │
├─────────────────────────────────────────┤
│           Rust 后端                       │
│  SSRF 防护 · 加密存储 · 路径遍历防护      │
├─────────────────────────────────────────┤
│           供应链安全                      │
│  SHA256 校验 · 可信域名 · 代码签名        │
├─────────────────────────────────────────┤
│           CI/CD 安全                      │
│  10 层自动化扫描 · 依赖审计 · 密钥检测    │
└─────────────────────────────────────────┘
```

## 1. SSRF 防护

防止攻击者通过订阅链接探测内网服务。

### 实现机制

**DNS 解析验证** (`validate_subscription_url_with_ip`)：
1. 解析域名的 IP 地址
2. 检查是否为私有 IP（`127.0.0.0/8`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`::1`、`fc00::/7`）
3. 确认安全后才发起 HTTP 请求

**私有 Host 拦截** (`is_private_host`)：
- `localhost`、`*.localhost`
- `*.local`、`*.internal`
- `*.test`、`*.example`、`*.invalid`
- `ip6-localhost`、`ip6-loopback`

**重定向链校验**（自定义 `redirect::Policy`）：
- 最多 5 次重定向
- 每次重定向验证目标 URL 的协议（仅 HTTP/HTTPS）和主机（非私有）
- 阻止跨协议重定向（如 `http://` → `file://`）

## 2. 加密存储

### 加密方案

| 组件 | 算法 | 参数 |
|------|------|------|
| 加密 | AES-256-GCM | 256 位密钥，96 位随机 Nonce |
| 密钥派生 | PBKDF2-HMAC-SHA256 | 100,000 次迭代，32 字节输出 |
| 编码 | Base64 | `v2:` + nonce + ciphertext |

### 机器指纹来源

| 平台 | 指纹来源 |
|------|---------|
| Windows | `MachineGuid`（注册表）+ 卷序列号 |
| macOS | `IOPlatformUUID`（IORegistry）+ 硬件序列号 |
| Linux | `/etc/machine-id` + `/sys/class/dmi/id/board_serial` |

### 密钥生命周期

1. **首次启动** — 收集机器指纹 → PBKDF2 派生密钥 → 持久化到平台特定路径
2. **后续启动** — 读取已持久化的密钥（不再重新派生）
3. **降级策略** — 指纹不可用时生成随机密钥并持久化
4. **最终降级** — 仅当前会话有效的临时密钥

### 加密数据范围

- 订阅 URL
- 订阅使用量元数据（`sub_info`：已用流量、总量、到期时间）

## 3. 路径遍历防护

### 文件名净化 (`sanitize_config_file_name`)

```
输入: "https://example.com/sub/../etc/passwd.yaml"
  ↓ URL 解码
  ↓ 提取文件名
  ↓ 检查 .. 和路径分隔符
  ↓ 检查空字节和控制字符
  ↓ 检查扩展名白名单
  ↓ 检查长度 (≤255)
  ↓ 检查 Windows 保留名
输出: "passwd.yaml" (或拒绝)
```

### 目录边界验证 (`validate_path_within_dir`)

- 优先使用 `canonicalize()` 获取真实路径后检查前缀
- 降级使用字符串前缀检查

### ZIP/TAR 解压防护

- 检查 `..`、绝对路径、路径分隔符
- ZIP 仅提取 `.exe` 或 `mihomo` 文件
- TAR 解压大小限制 200MB

## 4. 危险配置清除

自动扫描并移除 YAML 配置中的危险键：

| 键名 | 作用域 | 风险 |
|------|--------|------|
| `script` | 全局 | 远程脚本注入执行 |
| `script-path` | 全局 | 本地任意脚本执行 |
| `path` | `proxy-providers` | 任意文件读取 |

> 非 `proxy-providers` 上下文中的 `path` 键不受影响。

## 5. 供应链安全

### 内核更新

1. **可信域名** — 仅允许 `github.com`、`api.github.com`、`objects.githubusercontent.com`
2. **SHA256 校验** — 从 GitHub API 获取预期哈希值（`sha256:` 前缀字段）
3. **版本格式验证** — `v` 前缀 + 3 段数字 + 长度限制（3-25 字符）
4. **文件大小限制** — 压缩包 100MB，解压后 200MB
5. **临时文件** — UUID 命名防止 TOCTOU 攻击
6. **替换重试** — Windows 上文件替换失败最多重试 5 次

### Geo 数据更新

- 从 `MetaCubeX/meta-rules-dat` 下载 `geoip.dat` + `geosite.dat`
- 每个文件独立 SHA256 校验

### CI/CD 安全

发布流水线中的所有下载均进行 SHA256 校验，校验失败立即中止构建。

## 6. Tauri 权限控制

### 已授予权限

| 权限 | 说明 |
|------|------|
| `core:window:allow-close` | 关闭窗口 |
| `core:window:allow-start-dragging` | 窗口拖拽 |
| `core:window:allow-minimize/maximize` | 窗口缩放 |
| `core:window:allow-hide/show` | 窗口显隐 |
| `core:window:allow-set-focus` | 窗口焦点 |
| `core:event:allow-listen/unlisten` | 事件监听 |
| `autostart:allow-enable/disable/is-enabled` | 开机自启 |
| `dialog:allow-message` | 消息对话框 |
| `opener:default` | 打开外部链接 |

### 明确未授予权限

| 权限 | 原因 |
|------|------|
| `core:event:allow-emit` | 防止前端伪造事件 |
| `fs:*` | 防止前端访问文件系统 |
| `shell:*` | 防止前端执行命令 |
| `http:*` | 防止前端直接发起网络请求 |
| `clipboard:*` | 最小权限原则 |

## 7. 内容安全策略 (CSP)

```
default-src 'self';
img-src 'self' data:;
style-src 'self' 'unsafe-inline';
script-src 'self';
connect-src 'self' ws://127.0.0.1:* http://127.0.0.1:* ipc://localhost http://ipc.localhost
```

- 不允许加载任何远程脚本或资源
- 仅允许本地回环地址的网络连接（与 Mihomo 内核通信）
- `style-src 'unsafe-inline'` 用于 Tailwind CSS 运行时

## 8. 命令限流

通过 `RateLimiter` 实现命令级限流：

| 命令 | 限流间隔 |
|------|---------|
| `start_core` | 3 秒 |
| `download_sub` | 5 秒 |
| `exempt_uwp_apps` | 5 分钟 |

防止命令被频繁调用导致资源耗尽或竞态条件。

## 9. 自定义启动参数安全

禁止以下危险参数传递给 Mihomo 内核：

| 参数 | 风险 |
|------|------|
| `-d` | 指定工作目录 |
| `-f` | 指定配置文件 |
| `-ext-ctl` / `--external-controller` | 覆盖控制器地址 |
| `-secret` / `--secret` | 覆盖 API 密钥 |

## 10. 文件权限

| 平台 | 权限 | 说明 |
|------|------|------|
| Unix | `0600` | 仅所有者可读写 |
| Windows | DACL | 仅当前用户 + SYSTEM |

应用于：`config.json`、`metadata.json`、`run_config.yaml`。

## 11. CI/CD 安全扫描

10 个独立安全 Job，详见 [[Contributing#安全扫描|安全扫描]]。

## 12. Semgrep 自定义规则

| 规则 | 严重级别 | 检测内容 |
|------|---------|---------|
| `rust-osascript-privilege-escalation` | WARNING | `with administrator privileges` 提权 |
| `rust-command-format-arg` | WARNING | `.arg(format!(...))` 命令注入 |
| `rust-unsafe-block` | INFO | `unsafe {}` 内存安全 |
| `rust-hardcoded-crypto-constant` | WARNING | 硬编码加密常量 |
| `js-innerhtml-assignment` | WARNING | `innerHTML` XSS |
