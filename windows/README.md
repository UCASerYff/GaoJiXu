# 搞积蓄 Windows 版

面向 Windows 10/11 x64。当前源码版本为 **4.08**，构建号为 **11**，命令行显示 `4.08+11`。收支报表的本月收入和支出结构图、固定支出的十二个月实际支付图均共用各自的起点和绘图区。窄窗时柱排在对应的类别或月份及金额下方。

主窗口与四个小组件优先使用本机 Microsoft Edge 或 Chromium 的应用模式。找不到可用的应用模式入口时，在系统默认浏览器中打开。服务只监听 `127.0.0.1`。

关闭工作台后，「搞积蓄」仍在 Windows 通知区域运行。单击图标或选择「打开 搞积蓄」可恢复工作台。Windows 可能将图标放在隐藏图标区。选择托盘或工作台的「退出」会停止后台服务并关闭工作台和小组件。工作台有未保存的编辑时，可以返回编辑并保存，或放弃该次修改后退出。使用系统浏览器回退时，浏览器标签由浏览器管理。

Windows 桌面小组件可固定在前台、调整大小和位置、关闭或跳回主窗口。应用保存布局，退出后下次启动会恢复上次仍打开的固定窗口。布局保存在 `%LOCALAPPDATA%\GaoSeries\GaoJiXuDesktop\`，按资料目录分别管理。

任务栏窗口、开始菜单快捷方式和通知区图标共用从高清原图生成的多尺寸圆角图标。工作台和独立小组件按窗口 DPI 选择小图和大图，通知区图标按任务栏 DPI 选择。安装器创建的快捷方式和运行窗口使用相同的任务栏应用标识。

## 安装

从 [发布列表](https://github.com/UCASerYff/GaoJiXu/releases) 选择带 `windows-` 标签的公开发行条目，下载 MSI 安装包及同名校验文件。安装完成后从开始菜单打开「搞积蓄」。V4.08 源码构建提供每日收支与积蓄、净资产、固定支出和勇者冒险小组件的独立入口。安装程序同时为当前 Windows 用户注册 `gaojixu://`。升级或卸载前可在应用中选择「退出」。

安装程序将应用装在 `%LOCALAPPDATA%\GaoJiXu\`。通过 Windows「设置 → 应用」卸载，资料保留在原目录。此前的便携版与安装版使用相同的资料目录。

下载后可用 `Get-FileHash` 核验 MSI，并与同名 `.msi.sha256` 比对。以下命令适用于本地版本化候选。

```powershell
Get-FileHash -Algorithm SHA256 .\GaoJiXu-Windows-4.08-build11-x64.msi
```

安装包无 Authenticode 签名。构建 6 的隔离安装已在 Windows 11 x64 上验证。Windows 10 x64 未使用独立虚拟机验证。

## 构建

在 Windows x64 上使用 CPython 3.11 或 3.12 x64。

```powershell
cd windows
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

构建脚本将开发依赖下载到 `windows/build/`，运行回归测试，通过 PyInstaller 打包程序和应用资源，再用 WiX 生成 MSI。可交付的文件位于 `windows/dist/`。

高清原图更新后，从 `windows/` 运行 `python generate_icon.py` 可重建随程序和 MSI 打包的 ICO。

- `GaoJiXu-Windows-4.08-x64.msi`
- `GaoJiXu-Windows-4.08-x64.msi.sha256`

GitHub Actions 在 Windows 运行器上构建并静默安装 MSI，验证两个 x64 程序、应用资源、适用的已有 Windows 资料、流水、月供数据库、财务快照及卸载保留资料。安装包和校验文件作为 `GaoJiXu-Windows-4.08-x64` 构建产物上传。

可用独立路径构建并验收新版。升级测试以旧 MSI 安装应用，写入合成资料，再核对新版安装、降级保护和卸载保留资料。`--isolate-shell` 使用临时应用、升级家族和组件标识，Windows Installer 在临时目录中创建实际快捷方式，并注册临时 URI 协议。`--isolate-identities` 会跳过快捷方式和协议验证。

```powershell
cd windows
$work = Join-Path $PWD 'build/release-4.08.11'
$candidate = Join-Path $work 'candidate'
.\build.ps1 -BuildDirectory $work -DistributionDirectory $candidate
python tests/smoke_install.py "$candidate/GaoJiXu-Windows-4.08-x64.msi" --upgrade-from dist/GaoJiXu-Windows-4.06-build9-x64.msi --isolate-shell
```

只跑源码测试可使用以下命令。

```powershell
cd windows
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

Windows 托盘烟测使用合成资料和独立桌面。第一条命令验证正常启动、关窗留驻、托盘恢复和退出流程，需要 Node.js。第二条命令在 Explorer 中注册隐藏的测试图标，核对注册、重建和删除。

```powershell
python tests/smoke_tray.py --evidence build/tray-evidence
python tests/smoke_tray.py --shell-only
```

在 Linux 或 macOS 上也可以跑同一套测试。开发时启动界面：

```sh
cd windows
PYTHONPATH=src python3 launch.py --data-dir /tmp/gaojixu-dev --no-browser --port 8765
```

然后用浏览器打开 `http://127.0.0.1:8765/`。

## 资料和命令行

命令行程序 `GaoJiXu-cli.exe` 随 MSI 安装，可用于读取资料状态和写出小组件快照。它启动的服务采用无界面模式。关闭工作台后冒险仍可继续结算。

资料目录：

`%APPDATA%\GaoSeries\Savings\`

也可以用环境变量 `GAOJIXU_DATA_DIR` 或参数 `--data-dir` 改到别的目录。第一次打开空目录时需要本人确认「创建我的资料库」。程序不会在资料缺失、损坏、目录里已有其他文件，或版本高于 schema 24 时用空库覆盖原文件，也不会写自动备份。

| 参数 | 作用 |
| --- | --- |
| `--data-dir` | 资料目录。不设时使用 `%APPDATA%\GaoSeries\Savings\` |
| `--serve` | 启动只监听 `127.0.0.1` 的本地服务。无其他命令时也会启动服务 |
| `--no-browser` | 不调用系统浏览器 |
| `--port` | 服务端口。`0` 表示由系统分配 |
| `--create-empty` | 在空目录明确新建资料后退出；与 `--serve` 同时使用时新建后继续服务 |
| `--inspect` | 只读打印账户、流水、目标和等级条数，不打印备注 |
| `--widget-snapshot` | 写出 schema 2 的 `gaojixu-widget.json` |
| `--notify-monthly-change` | 在同一 Windows 会话中唤醒使用同一资料目录的月供接收器 |
| `--version` | 打印 `4.08+11` |
| `--widget TYPE` | 打开每日收支与积蓄 `calendar`、净资产 `net-worth`、固定支出 `expenses`或勇者冒险 `adventure` 窗口 |

旧版的权益页面链接会打开固定支出，旧权益小组件快捷方式会打开固定支出小组件。以前保存的权益与领取记录保留在月供库中。V4.08 删除订阅时保留旧领取记录的全部字段。

## 数据

| 位置 | 内容 |
| --- | --- |
| `library.json` | schema 24 保存账户、流水、导入审核、预算、周期规则、攒钱目标、积蓄记录、固定收入和冒险进度。日期是 Mac 的 Cocoa 秒（自 2001-01-01 UTC 起）。未知字段保留 |
| `settings.json` | 外观、语言、背景色、默认币种、预算结转 |
| `gaojixu-widget.json` | schema 2 财务快照，另有一份在 `IsolatedWidgetGroup/`。高于 schema 2 的已有快照不覆盖 |
| `monthly-account-bindings.json` | 固定支出订阅与流水账户的绑定 |
| `monthly-reconciliation.json` | 月供对账状态及 `__integratedMonthly` 已管理流水标识 |
| `IntegratedFinance/Monthly/monthly.sqlite` | 固定支出，保留历史权益和领取记录。表 `state` 只有一行 id=1 的 JSON，和 Mac 相同 |
| `IntegratedFinance/Monthly/authority.json` | 模式 `new` 或已核验的 `migrated` 才允许写入 |

Mac 上账本位于 `~/Library/Application Support/GaoSeries/Savings/`，小组件和月供位于 App Group `5G96498KGJ.com.gaojixu.savings`。Windows 不会读取那两个 macOS 路径，也不会注册 App Group。可以把 `library.json` 放到 Windows 资料目录；月供库放到 `IntegratedFinance/Monthly/`。两边不要同时写入同一份文件。

打开已经是 schema 24、且没有到期周期记账的库时，不改写 `library.json`。低于 24 的库会按 Mac 的迁移链补字段、补迁移事件并升到 24，原文件先读成功才写。

财务修订号是本程序自己的 SHA-256，算法与 Mac `JSONEncoder` 的字节不完全相同。只有本程序认定的财务内容变化时才推进 `financialUpdatedAt`。游戏结算不推进它。Mac 下次打开会按自己的算法重算修订号。

本仓库的账本金额在 `library.json` 里。Mac 源码把凭据放在钥匙串，不写进这个文件。Windows 版不另造凭据库，也不读取 macOS 钥匙串。

已授权的 Windows 月供提供方完成写入后可运行 `GaoJiXu-cli.exe --data-dir <同一资料目录> --notify-monthly-change`。该命令通过当前 Windows 会话的 `Local\GaoJiXu.MonthlyChanged.<资料目录哈希>` 命名事件唤醒接收器。事件没有业务载荷。接收器在启动时、收到信号时及每 60 秒重新读取已激活的本地权威库和授权凭据。自动记账只处理有同币种账户绑定的确认支付，撤销只影响曾由接收器管理的自动流水。安装回归使用隔离 SQLite 替身，外部应用尚待联调。

## Windows 功能

| 工作台 | 功能 |
| --- | --- |
| 总览 | 净资产、本月收支和预算、最近流水、当前目标和可展开的月历 |
| 收支 | 流水编辑、搜索和筛选、账户、信用账户和余额调整、同币种和跨币种转账、预算、周期记账、CSV 导入审核箱、报表 |
| 固定收支 | 固定收入确认到账、订阅、待核实账期、支付历史和账户绑定、到期事项、复盘及对账 |
| 攒钱 | 目标管理、积蓄明细、存取对应流水、统计和冒险奖励 |
| 冒险 | WebGL 立体战斗与营地、视角旋转与缩放、自动结算、装备、技能、宠物、祈愿、图鉴和成就 |
| 设置 | 模块设置、外观与数据页。可在文件资源管理器打开现用资料和小组件快照目录 |
| Windows 集成 | 系统托盘、固定支出提醒与测试通知、`gaojixu://` 跳转、可独立固定与恢复的四种桌面小组件 |

从「流水」或工作台更多菜单打开「导入审核箱」。UTF-8 CSV 每批最多 2,000 行。上传后，批次会存为待审核。每笔记录可以确认、保留待审核或跳过。疑似重复附上判断依据，确认重复入账需要逐笔选择。同批次内，存在明确转账线索且能唯一配对的同币种收支，可以审核后合并成一笔账户转账。

缺少必要资料的记录可补齐后再确认。带 UTC 偏移的时间保留原时刻，未注明偏移的时间按暂存或修正时的账本时区解释。跨币种转账需要核实转入币种和实际到账金额。重选同批流水会回到之前的审核状态。如果本批入账的流水已修改、删除或关联积蓄记录，整批撤销会停止。撤销时保留本批新建的账户。

## 已知限制

- Windows 冒险通过 WebGL 实现立体空间、相机、光照和动作动画，并沿用项目像素素材。WebGL 不可用时使用平面呈现。SpriteKit 动画、SceneKit 三维模型、系统字形和部分界面细节存在平台差异。
- 小组件使用独立 Windows 桌面窗口和开始菜单入口。Windows 11 Widgets Board 的 Win32 提供方需要包身份和包清单注册，目前 MSI 采用独立窗方式。[Microsoft Widget provider manifest](https://learn.microsoft.com/en-us/windows/apps/develop/widgets/widget-provider-manifest)
- 固定支出提醒按业务时区结算，应用运行时通过 Windows 托盘的 `Shell_NotifyIconW` 提交通知。设置中可以发测试通知。非输入测试桌面没有 Explorer 通知区域，真实系统横幅尚待验收。
- Windows 月供接收器使用本地会话命名事件。已有月供库缺少写入授权或核验标记时以只读状态打开。Mac 的离线迁移工具和钥匙串属于 Mac 环境。
- 同一资料目录应只由一个应用实例写入。
- 财务修订号的字节算法与 Mac 不同。两边先后打开时，Mac 会按自己的算法写回修订号；`financialUpdatedAt` 只在财务内容变化时前进。
