# Keep-Screen-On

[简体中文](README.md) | [English](README_en.md)

> Android 16 / LSPosed 屏幕常亮模块：阻止系统因超时息屏、接管手动亮度；极限实验模式忽略锁屏/息屏信号并吞掉电源键。

| 项目 | 环境 |
| --- | --- |
| Android | 16 |
| LSPosed | 2.2.1 |
| libxposed API | 102 |
| 构建参数 | `compileSdk 37` / `targetSdk 36` / `minSdk 31` |
| 应用 ID | `io.github.h1ddenadm1n.keepscreenon` |
| 作用域 | 系统框架（system_server）+ System UI |

| 下载 / 发布 | 链接 |
| --- | --- |
| LSPosed 模块页 | https://modules.lsposed.org/module/io.github.h1ddenadm1n.keepscreenon |
| 全部版本 / Releases | https://github.com/Xposed-Modules-Repo/io.github.h1ddenadm1n.keepscreenon/releases |
| 源码 | https://github.com/H1DDENADM1N/Keep-Screen-On |

模块不修改任何第三方应用代码，只在 **system_server** 与 **System UI** 中挂钩系统电源、输入与锁屏链路，并通过模块界面即时下发配置。架构参考自同作者的 Keep-Music-Playing（libxposed API 102、配置总线与远程配置文件发布方式一致）。

## 1. 功能概览

| 能力 | 说明 |
| --- | --- |
| 保持常亮 | 启用后持有系统级显示屏唤醒锁，阻止超时息屏与自动变暗 |
| 手动亮度 | 0–100% 滑条接管系统亮度（关闭自适应亮度），0% 为最暗（近黑），100% 为最大亮度 |
| 极限实验 · 忽略锁屏信号 | 拦截所有 `goToSleepInternal` 请求，并抑制 System UI 弹出锁屏 |
| 极限实验 · 忽略物理按键 | 亮屏时吞掉电源键/睡眠键，防止按键熄屏 |
| 兜底 | 极限模式下看门狗检测到屏幕变暗会自动点亮 |
| 即时生效 | 所有开关/滑条变动即时保存并下发，无需“保存配置” |

## 2. 工作原理

```mermaid
flowchart LR
    L["LSPosed"] --> S["system_server Hook"]
    L --> U["System UI Hook"]

    S --> S1["持有 SCREEN_BRIGHT 唤醒锁"]
    S --> S2["拦截 goToSleepInternal"]
    S --> S3["接管系统亮度（手动模式）"]
    S --> S4["吞掉电源/睡眠键（极限）"]
    S --> S5["看门狗自动点亮（极限）"]

    U --> U1["抑制 KeyguardViewMediator.doKeyguardLocked（极限）"]
```

| 机制 | 位置 | 关键点 |
| --- | --- | --- |
| 常亮 | `PowerManagerService` | `SCREEN_BRIGHT` 唤醒锁推出 `WAKE_LOCK_STAY_AWAKE`，使“就寝”判定为否，从而不透光、不息屏 |
| 息屏拦截 | `PowerManagerService.goToSleepInternal` | 普通模式仅拦截超时（reason=2）；极限模式拦截全部 reason |
| 电源键 | `PhoneWindowManager.interceptKeyBeforeQueueing` | 极限模式亮屏时对 `KEYCODE_POWER` / `KEYCODE_SLEEP` 返回消费 |
| 锁屏抑制 | `com.android.systemui.keyguard.KeyguardViewMediator` | 极限模式跳过 `doKeyguardLocked`，锁屏界面不再出现 |
| 亮度 | `Settings.System` 手动亮度 | 强制 `SCREEN_BRIGHTNESS_MODE=手动`，写入亮度值并在关闭时还原 |

> `goToSleepInternal` 的签名随版本变化：旧版为 `(long, int, int)`，Android 16 为 `(IntArray, long, int, int)`。模块按参数类型（`long eventTime` 之后一位）动态推导 reason 索引，兼容两种布局。

## 3. 安装与启用

```mermaid
flowchart TD
    I1["安装 APK"] --> I2["LSPosed 启用模块"]
    I2 --> I3["作用域：系统框架 + System UI"]
    I3 --> I4["重启手机"]
    I4 --> I5["打开模块，按需调整模式/亮度"]
    I5 --> I6["开始验证"]
```

| 变更 | 生效方式 |
| --- | --- |
| 首次安装、更新 APK、修改 LSPosed 作用域 | 重启手机 |
| 模块内开关/模式/亮度 | system_server 约 1.5 秒内应用 |
| 未勾选“系统框架” | 常亮、亮度、按键、息屏拦截均不生效 |
| 未勾选“System UI” | 仅锁屏抑制不生效，其余功能正常 |

> 作用域中的“系统框架”对应 `system`（system_server），“System UI”对应 `com.android.systemui`。两者分别对应电源/输入链路与锁屏链路。

## 4. 配置项总览

| 选项 | 默认值 | 作用 |
| --- | --- | --- |
| 启用模块 | 开启 | 模块总开关 |
| 工作模式 | 保持常亮（普通） | 普通模式 / 极限实验 |
| 屏幕亮度 | 100% | 0–100% 手动亮度；0% 最暗、100% 最大 |
| 忽略物理按键 | 开启 | 极限模式下吞掉电源/睡眠键 |
| 忽略锁屏信号 | 开启 | 极限模式下抑制锁屏界面 |

> 界面不再提供“保存配置”按钮：每次调整都会立即写入本地并下发到 system_server，约 1.5 秒生效。

## 5. 工作模式

| 模式 | 息屏 | 电源键 | 锁屏 | 适用场景 |
| --- | --- | --- | --- | --- |
| 保持常亮（普通） | 阻止超时息屏 | 仍可正常熄屏 | 正常 | 看视频、投屏、演示、监控 |
| 极限实验 | 拦截所有息屏/锁屏信号 | 亮屏时被吞掉 | 不出现 | 极限调试、无人值守实验 |

| 模式 | 额外行为 |
| --- | --- |
| 普通 | 仅拦截 `GO_TO_SLEEP_REASON_TIMEOUT`；亮度由滑条手动设定 |
| 极限 | 拦截全部 `goToSleepInternal` reason；吞键；抑制锁屏；看门狗自动点亮 |

## 6. 亮度控制

亮度滑条接管系统“手动亮度”，启用期间关闭自适应亮度。

| 滑条 | 系统亮度值 | 说明 |
| --- | --- | --- |
| 0% | ≈1（最小值） | 面板保持点亮的最暗亮度，视觉接近全黑 |
| 50% | ≈128 | 中等亮度 |
| 100% | 255 | 屏幕最大亮度 |

| 细节 | 行为 |
| --- | --- |
| 写入方式 | 同时写入整数亮度与 gamma 浮点亮度（由 `BrightnessSynchronizer` 保持同步），适配 Android 14+ |
| 0% 下限 | 钳制到最小点亮值（1），避免真正的 `0` 被系统视为“关闭显示”，从而破坏常亮 |
| 非破坏性还原 | 首次接管前把原亮度模式与数值保存到 `/data/system/kso_brightness_original` |
| 关闭模块 | 自动还原原亮度模式（自适应/手动）与原亮度值，并删除状态文件 |
| 跨重启 | 状态文件持久化，即使 system_server 重启或下次开机后再关闭模块，也能正确还原 |

## 7. 极限实验说明

```mermaid
flowchart TD
    E1["极限实验开启"] --> E2["拦截 goToSleepInternal（全部 reason）"]
    E1 --> E3["空掉电源/睡眠键（仅亮屏时）"]
    E1 --> E4["System UI 跳过 doKeyguardLocked"]
    E1 --> E5["看门狗：!isInteractive 时 wakeUp"]
    E3 --> E6{"屏幕是否点亮?"}
    E6 -- "亮" --> E7["吞键：按键不熄屏"]
    E6 -- "灭" --> E8["放行：保留手动点亮的逃生通道"]
```

| 行为 | 触发条件 | 结果 |
| --- | --- | --- |
| 吞电源键 | 极限 + 忽略物理按键 + 屏幕亮 | 按下电源/睡眠键无效 |
| 放行电源键 | 极限 + 屏幕已灭 | 允许按键点亮，避免卡死黑屏 |
| 锁屏抑制 | 极限 + 忽略锁屏 + System UI 已入作用域 | 不再弹出锁屏界面 |
| 自动点亮 | 极限模式 | 每约 1.5 秒检查一次，屏幕意外变暗即 `wakeUp` |

> 极限模式会显著增加耗电，并可能干扰依赖正常锁屏/休眠的安全机制（如生物识别、超时锁定）。仅建议在明确需要的实验环境短时使用。

## 8. 配置同步与生效

| 通道 | 作用 |
| --- | --- |
| 远程 SharedPreferences | 模块界面写入，system_server 读取 |
| 远程属性文件 | `keep_screen_on.properties`，system_server 每约 1.5 秒刷新，作为兜底 |
| 状态文件 | `/data/system/kso_brightness_original`，用于亮度安全还原 |

配置项：`enabled` / `mode` / `brightness` / `ignore_keys` / `ignore_lock`。

## 9. 验证矩阵

| 步骤 | 设置 | 预期 |
| --- | --- | --- |
| 1 | 普通模式，亮度 50% | 缩短屏幕超时后不自动息屏；亮度约为一半 |
| 2 | 拖动亮度滑条 | 系统亮度随滑条实时变化 |
| 3 | 普通模式按电源键 | 正常熄屏（普通模式不吞键） |
| 4 | 切到极限实验，亮屏按电源键 | 屏幕保持点亮，不熄屏、不弹锁屏 |
| 5 | 极限实验等待超时 | 屏幕保持点亮 |
| 6 | 关闭模块 | 亮度还原为原设置；超时息屏恢复 |

## 10. 日志速查

| Tag | 来源 | 关注点 |
| --- | --- | --- |
| `KSO` | 模块入口 | 加载进程、system_server 标识 |
| `KSO-System` | system_server | `Sleep hooks installed`、`Display wake lock acquired`、`Blocked sleep request` |
| `KSO-Keyguard` | System UI | `Installed N keyguard hooks` |
| `KSO-Bright` | system_server | 亮度应用/还原、状态文件读写 |
| `KSO-Config` | 模块进程 | 远程配置发布失败 |

可用 `logcat -s KSO KSO-System KSO-Keyguard KSO-Bright` 过滤。

## 11. 构建

| 要求 | 值 |
| --- | --- |
| JDK | 17 或更高 |
| Android SDK | 37 |
| targetSdk | 36 |
| Android Gradle Plugin | 9.5.3 |
| Gradle | 9.6.0（Wrapper） |

| 系统 | 命令 |
| --- | --- |
| Linux / macOS | `./gradlew :app:assembleRelease` |
| Windows | `.\gradlew.bat :app:assembleRelease` |

| 构建项 | 说明 |
| --- | --- |
| Release 产物 | `app/build/outputs/apk/release/app-release.apk` |
| Release 签名 | 读取未提交的 `keystore.properties`；缺失时构建未签名包 |
| 混淆 | Release 关闭 R8（`minifyEnabled false`），保留反射调用稳定 |
| 模块元数据 | `META-INF/xposed/module.prop` / `scope.list` / `java_init.list` |

> 发布用密钥与密码不得提交到仓库；`keystore.properties`、`*.jks`、`*.keystore` 已加入 `.gitignore`。

## 12. 限制与排查

```mermaid
flowchart TD
    T1["功能不生效"] --> T2{"LSPosed 已启用模块?"}
    T2 -- "否" --> F1["启用模块并重启"]
    T2 -- "是" --> T3{"作用域已授权?"}
    T3 -- "否" --> F2["勾选「系统框架」+「System UI」并重启"]
    T3 -- "是" --> T4{"对应模式已开启?"}
    T4 -- "否" --> F3["极限功能需切到极限模式"]
    T4 -- "是" --> T5{"亮度/锁屏仍异常?"}
    T5 -- "是" --> F4["查看 KSO-System / KSO-Bright 日志"]
    T5 -- "否" --> F5["按验证矩阵复测"]
```

| 限制 | 影响 |
| --- | --- |
| 依赖 LSPosed 与 Android 16 内部接口 | 其他版本或厂商 ROM 行为可能不同 |
| `goToSleepInternal` 等方法按名称+参数推导 | 若 OEM 大幅改动方法名/布局，Hook 自动跳过 |
| 亮度走系统手动亮度设置 | 个别 OEM 自适应亮度策略可能反复覆盖，模块会持续矫正 |
| 0% 钳制到最小点亮值 | 无法把面板真正“关闭”，仅视觉接近全黑 |
| 极限模式吞键 | 亮屏时电源键无效；黑屏时放行以便点亮 |
| 锁屏抑制依赖 System UI 作用域 | 未授权 System UI 时仅息屏拦截生效 |
| 唤醒锁与看门狗 | 持续点亮会明显增加耗电 |

## 13. 风险与暴露面

> 本模块不是隐身模块：对普通应用低可见，对安全扫描/风控与具备包可见性的应用可见。

| 观察者 | 能否感知 | 主要依据 |
| --- | --- | --- |
| 普通应用 | 通常不能直接发现 | 看不到模块构建的 Hook 逻辑 |
| 有 `QUERY_ALL_PACKAGES` 的应用 | 能 | 模块包名与应用入口 |
| 安全扫描 / RASP | 能 | LSPosed / Xposed 元数据、模块列表 |
| 读取系统设置的应用 | 能 | `SCREEN_BRIGHTNESS` 模式与数值被改为手动/指定值 |
| 依赖休眠/锁屏的应用 | 能通过行为感知 | 不再息屏、不再弹出锁屏 |

请仅将本模块用于个人学习、研究与授权测试，勿用于规避设备安全策略或违反所在地法律法规的场景。

## 14. 许可证

本项目采用 [Apache License 2.0](LICENSE) 发布，版权所有 © 2026 H1DDENADM1N。

架构参考的同作者项目 Keep-Music-Playing 同样采用 Apache License 2.0；第三方依赖（如 LSPosed / libxposed API、Gradle Wrapper）按各自许可证执行。本项目按“原样”提供，不附带任何担保；完整条款详见 [LICENSE](LICENSE)。
