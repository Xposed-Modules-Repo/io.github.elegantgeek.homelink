# HomeLink

给第三方桌面补上「默认桌面专属的应用快捷方式（app shortcuts）」能力 —— 独立 LSPosed 模块。

> 源码仓库（含完整 README、构建脚本、测试与真机验收清单）：https://github.com/ElegantGeek/HomeLink

Android 的 `ShortcutService` 只让系统默认桌面读写、触发应用快捷方式；第三方桌面没拿到 HOME role 时，调用 `LauncherApps.getShortcuts(...)` / `getShortcutIconFd(...)` / `startShortcut(...)` / `pinShortcuts(...)` 会被直接拒绝（`SecurityException: Caller can't access shortcut information`），`hasShortcutHostPermission()` 也是 `false`。

HomeLink 在 `system_server` 里只改**一个**判定点：只要调用者是用户安装的、声明了 HOME Activity 的第三方桌面，就放行快捷方式宿主权限。**不改系统真实默认桌面、不接管 HOME role、不碰系统数据库**——桌面的默认判定仍由 NoHome 那类模块或系统设置负责，两者互相独立、可同时安装。

## 特性

- **只 Hook 一个点**：`com.android.server.pm.ShortcutService.hasShortcutHostPermissionInner(String packageName, int userId)`。`LauncherAppsService` 所有快捷方式 API（读取 / 图标 / 监听 / 触发 / 固定 / 权限查询）最终都汇聚到这个「调用包名 == 默认桌面」的比对；极少数改名 ROM 若没有 inner，则退到 `hasShortcutHostPermission(String, int, int, int)`。
- **通用识别，不写死包名**：调用包必须 ① 非 `android` / `com.android.systemui` / 模块自身，② `FLAG_SYSTEM == 0`，③ 能解析到自己的 `ACTION_MAIN + CATEGORY_HOME` Activity（`MATCH_DEFAULT_ONLY`）。普通 App 不会声明 HOME，因此即使装了模块也读不到别人的快捷方式。
- **安全边界清晰**：不改 `getDefaultLauncher()`、不动 `RoleManager`、不碰 `canSeeAnyPinnedShortcut`；Hook 内全部 `try/catch(Throwable)`，异常只记日志、不 `setResult`；inner 方法存在但 hook 安装失败时逐级回退 outer（1.0.1）。
- **作用域只需系统框架**：`xposedscope` 指向 `@array/xposed_scope`，仅 1 项 `android`；**不要勾选桌面本身**。
- **小**：R8 压缩 + v1 签名，APK 约 6.6 KB。

## 放行后能用的能力

| 桌面调用 | 放行前 | 放行后 |
|---|---|---|
| `LauncherApps.getShortcuts(...)` | `SecurityException` | 可读动态 + 静态（manifest）快捷方式 |
| `getShortcutIconFd` / `getShortcutIconResId` / `getShortcutIconUri` | `SecurityException` | 正常取图标 |
| `startShortcut(...)`（含 extras / uri 深链） | `SecurityException` | 正常带参启动 |
| `pinShortcuts(...)` | `SecurityException` | 可固定，pin 状态归该桌面自己 |
| `registerShortcutChangeCallback(...)` | `SecurityException` | 应用更新动态 shortcut 时能收到刷新 |
| `hasShortcutHostPermission()` | `false` | `true` |

## 安装与用法（LSPosed / root）

1. 下载并安装 `homelink-1.0.1.apk`（见 Releases）。
2. 在 LSPosed 里启用 **HomeLink**。
3. 作用域只勾选 **系统框架（System Framework / `android`）**；若没显示推荐预勾选，手动勾「系统框架」。不要勾桌面。
4. 重启（或 LSPosed 软重启）。
5. 验证日志：`adb shell logcat -s LSPosed-Bridge | grep HomeLink`
   - `HomeLink: loaded in system_server`
   - `HomeLink: hooked hasShortcutHostPermissionInner`
   - `HomeLink: grant shortcut host permission to bitpit.launcher (user 0)`

## 已知限制

- 旧默认桌面已 pin 的快捷方式属于旧桌面私有数据，**不会迁移**；动态快捷方式与 manifest 静态快捷方式全部可读，新桌面自己 pin 的快捷方式之后可正常读取。
- 不处理 AppWidget、不接管 `requestPinShortcut` 确认弹窗；多用户非 0 仅尽力而为；系统自带桌面（`FLAG_SYSTEM`）不走本模块逻辑。

## 兼容性

- 最低 Android 8.0（API 26）；`targetSdk 29`、v1-only 签名（最小体积取舍，不影响 LSPosed；不适合上 Google Play）；Xposed API legacy 82。
- 目标环境 OnePlus 13 / Android 17 / LSPosed 2.2.2；目标方法签名已对照 AOSP `android16-release` 核实；真机验收清单见源码仓库 README。

## 校验

- APK 6,721 B，versionCode 2 / versionName 1.0.1，v1 签名、zipalign、非 debuggable、无权限、无导出组件、无 native 代码，APK 内 7 个条目。
- SHA-256：`a64a39561bcc405b5cb4fd448627c93e305c6375e5c57c277297ba7310b6da59`
- 连续两次构建哈希一致；构建可复现（固定时间戳、R8 压缩，同输入同 SHA-256）。
- JVM 逻辑测试 65 项断言通过（fake Android + fake Xposed）。

## 安全

- 不申请权限、不联网、没有导出组件、没有 native 代码。
- 只在 `system_server` 内 Hook 一个权限判定方法，不改默认桌面、角色或系统数据；禁用 / 卸载并重启即完全恢复。

## 声明

`stubs/` 下的 Xposed API 声明来自 Xposed / LSPosed 项目，遵循 Apache-2.0。模块本身仅供个人在自有设备上使用。
