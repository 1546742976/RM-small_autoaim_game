# RM 急停射击训练场

面向 RM 视觉组入门的 Windows 单机第一人称训练游戏，使用 Godot + GDScript。包含训练馆、原创“旧镇街区”和随机“箱阵考核”三张地图，三把免费枪械、第一人称双手及同步换弹动画。前两图为六靶训练，箱阵为一对一 bot 对战。

**只有爆头立即击杀；非头部命中无伤害，但阻挡子弹并计入命中。** 箱阵中的 bot 会主动寻找并攻击玩家，双方仅爆头致死。支持跳跃和人物实体碰撞，没有经济或护甲系统、多人联机、蹲伏或冲刺。可选的局域网控制接口允许外部程序接管玩家瞄准、单发与换弹。

运行 `builds/windows/RMPrecisionLab.exe`，无需 Godot 或 Blender。便携包位于 `builds/RMPrecisionLab-windows-x64.zip`，源工程入口为 `射击游戏/project.godot`。最新结果见 [验证记录](VALIDATION.md)，外观规范见 [UI_DESIGN.md](UI_DESIGN.md)，素材来源见 [素材清单](ASSET_MANIFEST.md)。

便携包解压后直接运行根目录 `RMPrecisionLab.exe`。独立 C++ 源码包为 `builds/RMControl-cpp-sdk.zip`，也包含在游戏包的 `sdk/cpp/` 中。

本版新增实体子弹、短尾迹、跳跃、高台路线及箱阵方向雷达。当前媒体位于包内 `media/projectile/` 与 `media/radar/`；旧目录属于历史版本。

## C++ 视觉程序接入

通过 `-- --control --control-token=YOUR_TOKEN` 启用接口，默认监听 IPv4 `0.0.0.0:47650`。普通启动不监听端口。Ubuntu 上的 C++ 程序可获取 JPEG 第一人称画面并发送视角角度增量、单发和换弹；不提供靶子坐标或检测框。你继续负责开局、WASD 与空格跳跃，Esc 暂停始终优先。断连或两秒无有效请求会暂停并恢复人工接管能力。

客户端、OpenCV 算法接入模板和联调工具位于 `sdk/cpp/`；默认检测函数为空，不会自行射击。构建、局域网连接、协议及失效规则见 [CONTROL_API.md](CONTROL_API.md)。

## 游戏流程

主菜单 → 选择地图与枪械 → 3 秒倒数 → 训练／考核 → 成绩结算。训练馆和旧镇为 60 秒；箱阵考核不限时。

准备页可反复选择地图与枪械，没有等待时间和费用；点击开始后锁定本轮配置。第一次启动默认“旧镇街区 + 沙鹰”，选择在本次启动期间保留，没有存档。

倒数期间不能移动、瞄准、开火或换弹，靶子静止。倒数结束后开始训练。时间结束或全部弹药用尽后结算；最后一发先处理命中与击杀，再显示成绩。“再练一轮”保留地图与枪械并恢复完整弹药、靶子和零成绩，重新倒数；“更换配置”回到准备页。

| 操作 | 功能 |
|---|---|
| WASD | 移动，松键自然减速，反向按键更快减速 |
| 鼠标 | 瞄准 |
| 左键 | AK、M4 可长按持续射击；沙鹰每次点击一发 |
| 空格 | 落地后跳跃；按住不连续跳，不支持二段跳 |
| R | 手动换弹 |
| Esc | 暂停／继续；准备页返回菜单，操作说明返回原页 |
| Tab / Shift+Tab、Enter / Space | 菜单焦点移动与确认 |

B、E 没有游戏交互。切换到其他窗口会自动暂停。暂停冻结倒数、训练、移动、冷却、换弹及动画、靶子动作和刷新。暂停中打开操作说明不会继续计时。

## 界面

训练馆和旧镇保留顶部时间、右下弹夹／备弹、中央准星；箱阵隐藏时间，在左上角显示方向雷达。换弹时弹药旁出现“换弹中”。落地停稳时准星收拢为暖白色，移动或空中时展开为琥珀色；冷却、换弹或无弹时降低亮度，准星形态仍表达精度。非头部命中出现浅色标记，爆头为琥珀色标记。没有生命、速度、实时成绩、目标头顶编号或常驻操作说明。


结算仅显示击杀数、命中率及结束原因。命中率 = 命中靶子的发数 / 实际发射数；零分母为 0%。内部仍保留发射、命中和爆头计数用于规则验证。

## 地图

- **箱阵考核**：72 × 42 米长方形，玩家与一个 bot 分居长轴两端。中段三条至少 4 米宽的曲折主路、四条横向连接口；2 米立方体箱子堆叠 1～3 层。每次开始／重开改变道路拐角、连接位置和箱高，暂停恢复不换图。箱子不可破坏或推动，阻挡人物和子弹。另设三个 2 米高、4×4 米的平台，每个平台两端都有 2 米宽楼梯，玩家和 bot 均能上下；三条主路及四个连接口保留。9 米高围墙封闭场地。

- **旧镇街区**：原创 48 × 44 米街区，以地中海小镇的石板街、旧灰泥、陶瓦、百叶窗、拱门和庭院为外观方向。围绕中央建筑可完整绕行；长街、弯巷和庭院各有一静一动两个人物。道路平坦，不需要跳跃。上层窗户、阳台和门是建筑装饰，不能进入。
- **训练馆**：保留原有室内灰盒训练场、通道、掩体和目标布置，适合固定视线的急停训练。

前两张训练地图各有三个静止靶和三个沿预设路线往返的移动靶。头部、躯干、颈部、上下臂、手、大腿、小腿及脚均配置骨骼跟随碰撞体。爆头后立即关闭命中区域，播放倒下动作，1 秒后恢复，不重复计分。

## 武器与规则

速度比 = 当前真实水平速度 / 正常最大移动速度。**移动时也可以开枪；落地且速度比严格小于 0.34 时，子弹才朝准星指向的位置精准发射。** 大于或等于 0.34 或处于空中时，每发独立随机散布，不随速度继续扩大；允许散布射击随机命中头部并击杀。

散布半径为沿原瞄准方向距离的 **20%**：在前方 10 米的垂直截面上，落点距离中心不超过 2 米；等效散布锥半角约 11.31°。使用圆盘均匀面积采样 `r = 0.2 × sqrt(U)`、`θ = 2πV`，将偏移转换为子弹飞行方向。精度读取实际发射瞬间的真实水平速度，落地且低于门槛立即恢复，不增加恢复延迟。

仍须满足训练阶段、冷却结束、弹夹非空且未在换弹。被拒绝的短按不扣弹、不计射击次数、不排队补射，也不消耗散布随机数；步枪持续按住时按射速等待下一发，松开后不补射。精准射击同样不消耗随机数。玩家子弹从枪口生成，直径 2 厘米、速度 25 米／秒，直线飞行，最多 100 米／4 秒；使用 Area3D 接触与每物理步连续球体扫掠防止穿透薄墙。枪口被墙挡住时不会越墙生成。可见弹体与最长 0.75 米短尾迹表现飞行，靠近镜头的尾迹隐藏，避免近裁面闪条。子弹互不碰撞，忽略发射者；人物实体胶囊负责走位碰撞，骨骼头身区域负责命中。相机射线只确定瞄准点，不结算伤害；不增加重力下坠或累积后坐力。

| 免费武器 | 弹夹 / 备弹 | 射击间隔 | 换弹时间 |
|---|---:|---:|---:|
| 沙鹰 | 7 / 14 | 225 ms | 2.2 秒 |
| AK-47 | 25 / 50 | 100 ms | 2.5 秒 |
| M4A1 | 30 / 60 | 90 ms | 3.1 秒 |

玩家每回合总弹药为三个满弹夹。提前换弹保留余弹，只扣除补足所需备弹；备弹不足则装入剩余弹药。空弹夹且有备弹时自动换弹，满弹夹或无备弹不启动换弹。换弹中可移动、不能开火，结束时才补弹。

AK、M4 按住左键按各自射速持续射击，松开即停止；沙鹰长按只发射一发。手动或自动换弹都会结束本次持续射击，换弹完成后必须重新按下左键，换弹中的点击不会排队。暂停、结算、菜单和控制权切换也会清除长按状态。程序接口仍为一次 `act` 最多一发。

三枪使用统一绑定的战术长袖、全指手套双手，分别提供空仓与提前换弹动作。空仓换弹包含机械收尾，提前换弹省略该动作；两种动作均保持表中时长。取匣、插匣、机械收尾配有同步音效。动画与音效跟随换弹时钟，暂停时冻结，中断时复位；不改变镜头或命中判定。

移动最大速度 6 m/s，普通加速度 30 m/s²，松键减速度 12 m/s²，反向加速度 48 m/s²；物理频率 120 Hz。玩家初始跳跃速度 6.3 m/s、重力 20 m/s²，约跳高 1 米；人物胶囊高 1.8 米、半径 0.3 米，顶头和走位会被实体阻挡，无坠落伤害。

## 开发结构

| 模块 | 职责 |
|---|---|
| `scripts/projectile_system.gd` | 实体飞行、球体连续扫掠、短尾迹与单次命中 |
| `scripts/main.gd` | menu / setup / countdown / training / results，输入、发射及命中统计 |
| `scripts/game_hud.gd`、`reticle.gd` | Godot 原生界面、静态预览、几何准星与短暂反馈 |
| `scripts/arena.gd` | 地图目录与切换，一次只持有一张地图；训练图六靶、考核图独立对手 |
| `scripts/yard_layout.gd`、`assessment_yard.gd` | 随机道路、箱堆、道路网格、高台、三维导航及场地生成 |
| `scripts/assessment_duel.gd`、`duel_bot.gd` | 考核胜负、玩家头身区域、对手感知与射击 |
| `scenes/maps/`、`scripts/*hall.gd`、`old_town.gd` | 地图几何、灯光、出生变换、目标路线和验证路径 |
| `scripts/map_geometry.gd` | 地图共享几何辅助函数 |
| `scripts/game_rules.gd`、`weapon_controller.gd` | 武器参数、射击许可、弹药和换弹时间；射击许可不依赖速度 |
| `scripts/shot_direction.gd` | 落地精度门槛与子弹散布；由命中模块在实际发射时调用 |
| `scripts/player_controller.gd`、`weapon_view.gd` | 玩家、镜头、握持与换弹表现 |
| `scripts/training_target.gd`、`trainee_visual.gd` | 命中区域、运动端点、击杀刷新与人物表现 |
| `assets/models/`、`assets/town/`、`assets/ui/` | GLB、2K 地图材质、离线渲染的地图与枪械预览 |
| `tests/` | 规则、真实场景检查、实机录制与实时性能测量 |

地图提供 ID、名称、预览路径和出生位置／朝向；两张训练图另提供六组目标配置，考核图提供独立对手出生点及道路网格。目标配置含位置、朝向、移动类型及两个运动端点。地图切换释放旧地图节点、灯光与目标。界面通过信号提交选择，不结算伤害。`control_bridge.gd` 负责可选 TCP 接口、取图及控制权；外部射击仍通过原武器与命中流程。

## 运行、构建与素材重建

使用 **Godot 4.7.2 Standard**，无需 .NET。保留 Forward+、Windows D3D12、Jolt Physics。默认窗口 1280×720，最小 960×540；中文字体随包提供。在 Godot 导入 `射击游戏/project.godot`，完成导入后按 F5。

在仓库根目录运行：

```powershell
$godotExe = 'D:\Downloads\Godot_v4.7.2-stable_win64.exe\Godot_v4.7.2-stable_win64_console.exe'
& $godotExe --headless --path '.\射击游戏' --editor --import --quit
& $godotExe --path '.\射击游戏'
& $godotExe --headless --path '.\射击游戏' --script res://tests/test_rules.gd
& $godotExe --headless --path '.\射击游戏' -- --smoke-test
# 首次构建需匹配的 Windows 模板
python -m pip install requests
python tools/fetch_windows_template.py
.\tools\build_windows.ps1 -GodotPath $godotExe
```

构建脚本导入、执行规则和场景检查、导出嵌入资源的 EXE，并复制文档与许可证。`licenses/` 必须随游戏分发。游戏及构建均不依赖素材网站在线服务。

素材已随工程提供，以下仅用于重新获取和制作：

```powershell
python tools/acquire_map_materials.py
python tools/acquire_visual_assets.py --blender
$blenderExe = '.\tools\cache\visuals\blender-4.5.3-windows-x64\blender.exe'
& $blenderExe --background --python-exit-code 1 --python tools/prepare_visuals.py
& $blenderExe --background --python-exit-code 1 --python tools/prepare_first_person.py
python tools/prepare_reload_audio.py
& $blenderExe --background --python-exit-code 1 --python tools/prepare_actor.py
& $godotExe --path '.\射击游戏' -- --previews "--capture-dir=$PWD/射击游戏/assets/ui"
& $godotExe --headless --path '.\射击游戏' --editor --import --quit
```

`--spread-demo --capture-dir=<绝对路径>` 生成移动射击与急停精准射击对比，可配合 `--write-movie` 录制；校准板、落点标记与标题只出现在演示模式，不改变正常游戏界面。

规则检查包含固定种子的 10,000 发圆盘分布检查；场景检查覆盖两图 × 三枪的精度边界、实体子弹头身命中、墙体遮挡和最后一发结算。独立 EXE 使用 `-- --smoke-test --capture-dir=<绝对路径>` 可执行相同场景检查并保存画面，详见 `VALIDATION.md`。

`--showcase --capture-dir=<绝对路径>` 录制流程及地图截图；使用 Godot `--write-movie` 可输出固定步长 AVI。`--benchmark` 独立测量两图、两种尺寸，各预热 240 帧并测量 30 秒，包含行走与换弹。录制时的帧率不当作实时性能证据。

第一人称版本的检查与演示可通过以下命令重新执行（图形检查使用导出的 EXE）：

```powershell
python tools/update_asset_inventory.py
python tools/run_viewmodel_validation.py --engine builds/windows/RMPrecisionLab.exe --mode checks
python tools/run_viewmodel_validation.py --engine builds/windows/RMPrecisionLab.exe --mode captures
python tools/run_viewmodel_validation.py --engine builds/windows/RMPrecisionLab.exe --mode records
python tools/run_viewmodel_validation.py --engine builds/windows/RMPrecisionLab.exe --mode benchmark
python tools/run_export_regression.py
# 联调前按 sdk/cpp/README.md 构建 C++ 客户端到 artifacts/cpp-build
python tools/run_control_validation.py --game builds/windows/RMPrecisionLab.exe --export --case probe --resolution 1280x720 --out artifacts/first-person/cpp-probe
# 当前完整版本打包使用末尾“箱阵考核规则与复现”中的命令
```

结果存放于 `artifacts/first-person/`；打包前还需完成最终 EXE 的输入、完整流程和程序控制回归，并写入实际画面检查记录。模型制作源文件另附 `builds/RMPrecisionLab-first-person-source.zip`，包含三份可编辑 Blender 文件、制作脚本及许可证。GLB 动画采用 120 Hz 烘焙与导入，运行时无需 Blender。

## 许可证

当前项目原创代码与原创地图采用 [MITNC 1.1](LICENSE)。此前按 MIT 发布的版本仍适用其原许可证。外部模型按各自许可证分发，参见 [ASSET_MANIFEST.md](ASSET_MANIFEST.md)。地图材质为 ambientCG CC0；字体为 Noto Sans SC / SIL OFL 1.1。Godot 声明见 `THIRD_PARTY_NOTICES.md`。新增素材支出为 0 元。


## 箱阵考核规则与复现

3 秒倒数后开始不限时的一对一对战，不循环刷新。击倒对手获胜、玩家被爆头失败，双方死亡为平局。死亡或玩家弹尽后停止新射击和换弹，等待所有在途子弹命中或到期（最多 4 秒），再给出结果；活着的一方仍可移动和跳跃，已死亡一方停止移动。因此不同帧命中的双方子弹也可能形成平局；最后一发击杀优先于弹尽失败。两张限时训练图到时也等待已发射子弹结算，暂停冻结全部计时和飞行。

极限 bot：统一启用，不设难度选项。全知获得玩家位置与实际速度；真实头部可见且枪口、预测射线无遮挡才能射击。6 米／秒移动、240 米／秒² 急停、30 毫秒反应、1440°／秒转身，视觉距离 80 米、视野 120°。零误差预测瞄头，bot 专属实体弹为 150 米／秒，70 毫秒一发持续连射，轮间不额外等待。25 发弹匣、650 毫秒换弹、补充备弹。这是刻意偏向 bot 的非对称强度，玩家武器参数保持原值。

bot 只在落地、速度比严格小于 0.34 且已瞄准时开火。头部不可见时执行换位与追击，评估附近 8 米的箱角掩体与探头点；头部不可见且低弹药时在掩体中提前换弹，空仓立即换弹。三维导航支持楼梯高台，卡住后重新寻路并换目标。固定 AK、25 发弹匣、650 毫秒换弹、补充备弹，玩家弹药规则不变。

战术跳跃使用与玩家相同的初速度 6.3 米／秒和重力 20 米／秒²；安全侧移或低障碍条件下才起跳，冷却 3 秒、每次换位一次。起跳前做完整胶囊轨迹和落点检查，拒绝低顶、两米箱体、边界及明显落差；空中不射击。没有安全落点时继续走路。

每次开局重新生成道路、箱高与平台位置，等待导航完成后开始倒数；暂停不重建。固定种子检查参数：`-- --assessment-seed=123`，有意重复同一布局。地图种子、箱堆、路径、雷达和 bot 坐标均不进入 C++ JSON 或图像接口。玩家窗口雷达不参与 bot 感知。

当前版本构建后执行：

```powershell
python tools/run_projectile.py --export
python tools/run_projectile.py --export --size 960x540
python tools/run_projectile.py --export --mode radar
python tools/run_projectile.py --export --mode radar --size 960x540
python tools/run_projectile.py --export --mode demo
python tools/run_export_regression.py --out artifacts/projectile/regression
python tools/run_control_validation.py --game builds/windows/RMPrecisionLab.exe --export --case probe --map assessment_yard --resolution 1280x720 --out artifacts/projectile/cpp-probe
python tools/package_release.py
```

原 `tools/run_assessment.py` 的检查、演示和性能命令转发至当前实体子弹工具。当前证据在 `artifacts/projectile/`、`artifacts/radar/`，构建时另有无窗口日志。`--mode benchmark` 提供三个随机布局各至少 30 秒的实机采样；录制帧率不作为实时性能证据。

完整源工程包为 `builds/RMPrecisionLab-godot-source.zip`。验证与未完成事项见 VALIDATION.md：**独占显卡环境的稳定 60 FPS 验收和 Ubuntu NUC 实体跨机验证仍待复测**，按既定选择先交付，不把历史共享显卡样本视为本版通过。

## 方向雷达与战斗声音（2026-11-15）

左上角仅保留方向盘，上方代表当前朝向；琥珀扇区提示敌人在前后左右及四个斜方向之一，没有地图、通道、箱子、距离或高度。方位每 0.5 秒采样，转身即时改变相对方向，边界采用 5° 滞回；水平重合时显示无方向淡环。1280×720 下大小 140×140、边距 24；960×540 下 112×112、边距 16。雷达只在本地箱阵训练／在途结算显示，程序 JPEG 不含雷达。

子弹保持无重力的直线飞行，移动散布只影响初始方向。玩家在所有地图、bot 在箱阵具有脚步声，每实际落地水平移动 1.6 米触发一步；空中及原地顶墙不产生行走声，落地一次轻响。高台／木楼梯为木质声，其他地面为硬地声。敌方脚步为三维定位，24 米听距，遮挡额外降低 8 dB 并低通到约 1.8 kHz；不改变 bot 感知。

沙鹰为厚重低频冲击、AK 为爆裂音、M4 为短促机械音，每枪三个变体。脚步与枪声使用独立随机源，不影响射击散布。音效为原创合成 PCM，可运行 `python tools/prepare_combat_audio.py` 重建；未将合成音源描述为真实枪械录音。暂停冻结播放、重开清空，换弹及命中声继续复用。

音效实机录制：`python tools/run_audio_demo.py`。当前包内 `media/audio/audio-demo/demo.mp4` 展示三枪和双方脚步；`gun-comparison.wav` 按沙鹰、AK、M4 的顺序各播放三发。音效主观试听与性能／跨机验证的未完成项见 VALIDATION.md。


音色微调（2026-11-15）：行走与落地声降低高频噪声、加强低沉脚感；三枪增强瞬态高频并缩短尾音，沙鹰／AK／M4 音源长度分别为 0.24／0.15／0.11 秒。射速、音量、空间衰减和玩法规则不变。对比试听为 `media/audio-tone/before-after.wav`，依次为硬地、木地、落地、沙鹰、AK、M4，每组先旧后新。


## CS2 方向音效调整（2026-11-15）

本轮以 CS2 为听感方向，使用本项目原创合成素材，并非 Valve 原声或经过原版采样比对的复刻。当前有声事件已统一：三枪各 3 个变体，硬地／木地／落地各 4 个变体，头部／身体命中各 3 个变体，三枪取匣／插匣／机件回位共 9 段；合计 36 个 48 kHz、16-bit 单声道 WAV。无新增音乐、语音或菜单提示音。

枪声采用有限频带的爆裂起音、低频枪口冲击、短早期反射与机械收尾，避免上一版过强的高频白噪声；脚步保留低沉触地声并加入鞋底二次接触；换弹增强金属卡扣与机件回位。命中取消电子音，改为头部与身体不同的短冲击声。暂停、时间同步、音量、射击散布随机数和战斗规则保持原流程。

生成：`python tools/prepare_combat_audio.py` 与 `python tools/prepare_reload_audio.py`。原声音频未使用；项目原创音源采用 [MITNC 1.1](LICENSE)，此前发布版本的 MIT 授权不变。试听 `media/cs2-audio/sound-showcase.wav`，顺序及时间点见同目录 `showcase-order.json`。以本节为最新音效规格；旧节保留修改历史。


专家 bot 验证入口：`-- --bot-checks --capture-dir=<目录>`；`--bot-quick` 仅运行定点检查。对照测试使用固定种子的旧版控制器，每类目标新旧各 30 局，8 秒未击杀记为截断值；测试代码不会出现在正常 HUD 或网络协议中。


## 零误差锁头（历史参数，已由极限版本替代）

头部进入真实视野后优先取消地面追击／换位并急停，直接瞄准实体弹拦截点；0.18 秒反应、落地、速度比严格小于 0.34、武器就绪及射线无遮挡全部满足才开火。枪械方向跟随射击方向，身体保持有限转速。固定 AK 轮内每发 100 ms、轮间 150 ms，换弹 2.5 秒，近距离四发／远距离三发不变。

锁头期间不主动提前换弹、不起跳；已在空中则完成落地，已换弹则等待完成，空仓自动换弹不变。头部被遮挡立即停火，短暂遮挡冻结已积累反应，超过 0.15 秒重新计时。仅身体可见不锁头。子弹保持 25 米／秒真实飞行和碰撞，不会跟踪目标或直接判死，突然变向仍能躲开。

专项复测：`python tools/run_lock_validation.py`；图形演示加 `--demo`，960×540 截图加 `--size 960x540`。当前媒体与检查边界见 VALIDATION.md。


## 极限压制（当前版本）

极限反应和持续火力取代历史点射参数；仍需落地急停、受墙体遮挡，只有爆头击杀，不直接判死、不追踪飞行中的目标、不提高 bot 生命值。玩家子弹仍为 25 米／秒，bot 子弹为 150 米／秒，最大射程均为 100 米，存活时间分别最多 4 秒和约 0.667 秒。换弹姿态按 bot 的 650 毫秒时长同步。

当前专项入口：`python tools/run_extreme_validation.py`。旧版锁头演示和对照数据属于历史记录。本轮只复核反应、持续射击、换弹、弹速隔离、薄墙、暂停／结算及少量实体弹交战，不重复全图／网络测试。测试目标不会还击，不能用其结果证明真人无法取胜。


项目维护：ThomasYx

<!-- ThomasYx -->
