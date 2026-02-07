主入口是哪个、模块怎么组成、Win10 怎么编译（可落地命令）。

1) 先回答：哪个是“主仓库”？

在 SalomePlatform 里，真正意义上的“主入口”是：

sat：构建驱动器（Python 工具），负责 prepare/compile/environ/launcher 等完整流水线。

sat_salome：SAT 的“配置中心”（一堆 .pyconf，定义 SALOME 在不同平台/版本下要拉哪些源码、怎么编、用什么选项）。

你截图里那些 geom / smesh / kernel / medcoupling / shaper ... 都是独立模块仓库，它们本身不承担“把整个 SALOME 拼起来”的职责——SAT 才是拼装器。

官方也明确建议：开发者自编译推荐走 SAT（而不是你手工一个个 clone + cmake）。

2) SALOME 的模块组成（你截图里这几个怎么理解）

以你图里的几个为例，按层次理解最清晰：

平台“地基”

KERNEL：平台内核/基础服务（会话、Study、CORBA 等）。

GUI：通用界面框架（Qt UI 壳、通用交互/窗口等），并且 GUI 明确依赖 KERNEL。

核心能力模块

GEOM：几何建模/几何操作模块（底层通常依赖 OCCT）。

SMESH：网格生成/编辑模块（可从几何生成网格、各种编辑/质量控制/VTK 视图等）。

MEDCoupling：数值场/网格数据交换与处理（MED 生态相关）。

CAD/参数化建模方向

SHAPER：偏“参数化 CAD”与建模工作流的模块（在 SALOME 里相对更像 CAD Workbench）。

结论：你不需要找“一个主仓库”；你要找的是 SAT + SAT_SALOME，它们决定“到底拉哪些模块、按什么顺序、怎么编”。

3) Win10 上“能成功”的编译路线（官方推荐的那条）
关键点：不要从 0 搭第三方依赖

在 Windows 上，最容易成功的方式是：先下载官方 Windows 预编译发行包（它带齐大多数 prerequisites），再用 SAT 进入 developer/重编某些模块。官方 9.15 明确支持 Windows 10（兼容 Win11）。

同时，SAT Wiki 的 Windows 流程也是以 SALOME-9.x.x.zip / SALOME-master.zip 这种官方包作为起点来讲的。

4) 你照抄就能跑的 Win10 步骤（命令级）

下面用 SALOME-master 举例（官方 wiki 也是这么写的）；你换成 SALOME-9.15.0、SALOME-9.14.0 这种 release 包同理。

目录建议尽量短：比如 C:\S\...（Windows 路径过长是常见死因之一）

Step A — 准备 workspace + 解压官方包

从官网 download page 获取 Windows 发行包（zip），解压到类似：

C:\S\SALOME-master\ 或 C:\S\SALOME-9.15.0\

Step B — clone SAT / SAT_SALOME 并注册

在 C:\S 下开一个新的 CMD（别先跑任何 env_build 之类脚本）：

cd C:\S
set SALOME_WORKSPACE=%CD%

git clone https://github.com/SalomePlatform/sat.git SAT
git clone https://github.com/SalomePlatform/sat_salome.git SAT_SALOME

cd %SALOME_WORKSPACE%
copy /Y SAT_SALOME\salome-W10.pyconf SAT_SALOME\salome.pyconf

REM 用 SALOME 自带的 Python 跑 SAT（非常关键）
SALOME-master\W64\Python\python.exe SAT\sat init --add_project %CD%\SAT_SALOME\salome.pyconf

SALOME-master\W64\Python\python.exe SAT\sat config --list


这段就是官方 wiki 的 Windows 步骤核心。

Step C — 运行 install_bin.bat 修路径（强烈建议）

官方 wiki 说它会“parse all files 并修复路径”。

cd %SALOME_WORKSPACE%
call install_bin.bat --application SALOME-master


（你也可以用 --clone-sat 让它代做部分步骤，wiki 也提到了。）

Step D — 生成环境与启动器（environ/launcher）
cd %SALOME_WORKSPACE%
SALOME-master\W64\Python\python.exe SAT\sat environ  SALOME-master-windows
SALOME-master\W64\Python\python.exe SAT\sat launcher SALOME-master-windows


Step E — 拉源码（prepare）

全拉：

cd %SALOME_WORKSPACE%
SALOME-master\W64\Python\python.exe SAT\sat -o "APPLICATION.properties.git_server='github'" prepare SALOME-master-windows


只拉 SALOME 模块（不碰某些非必要项）：

SALOME-master\W64\Python\python.exe SAT\sat -o "APPLICATION.properties.git_server='github'" prepare SALOME-master-windows --properties "is_SALOME_module:yes"


只拉某个模块（比如 SHAPER / SMESH）：

SALOME-master\W64\Python\python.exe SAT\sat -o "APPLICATION.properties.git_server='github'" prepare SALOME-master-windows -p SHAPER


Step F — 编译（compile）

只编一个模块（推荐你先这么干，成功率最高）：

cd %SALOME_WORKSPACE%
SALOME-master\W64\Python\python.exe SAT\sat -o "APPLICATION.properties.git_server='github'" compile SALOME-master-windows -p SHAPER --clean_all


或多个模块：

SALOME-master\W64\Python\python.exe SAT\sat -o "APPLICATION.properties.git_server='github'" compile SALOME-master-windows -p SHAPER,SMESH --clean_all


5) 你之前“全部失败”的高概率根因（Windows 上最常见）
根因 1：环境变量被你本机 Python / Qt 污染

Windows 下 SAT 构建时，如果捡到了你系统里的 Python/Qt，很容易炸（尤其 GUI）。论坛里有人就是因为 SAT 选错了 Python/Qt 导致 GUI install 失败；建议清理 %PATH%，并且不要先跑 env_build.bat，用干净 CMD 直接跑 SAT。

你要记住一句：全程尽量用 ...\W64\Python\python.exe 来跑 SAT。

根因 2：GUI 文档生成（Sphinx）导致 install 阶段失败

同一个帖子里，GUI install 失败最后通过 关掉文档构建解决（改 GUI.pyconf 里的 SALOME_BUILD_DOC=OFF），或者强制重装指定版本 Sphinx。

根因 3：路径长度/空格/中文目录

SALOME 模块多、层级深，Windows 默认路径长度限制经常踩雷。把 workspace 放 C:\S\ 这种短路径，能直接减少一大类失败。

6) 给你一个“最低成本的成功目标”

你先别追求“一口气把全家桶都编了”。

按上面的流程，先做到：prepare -p SHAPER + compile -p SHAPER 成功。
原因：

你能验证 SAT 流水线、环境、工具链、路径修复都对了；

然后再逐步加 SMESH / GEOM / MEDCoupling，每次只加 1 个，定位问题会非常快。

7) 如果你愿意把失败信息贴出来，我可以直接定位到“哪一步错”

你不用重新描述过程，直接给我三样东西即可（复制文本即可）：

你运行的那条 SAT 命令（prepare/compile 的完整命令行）

失败模块对应的 LOGS/<MODULE>/cmake.txt 最后 50 行

BUILD/<MODULE>/CMakeCache.txt 里跟 Python、Qt 相关的几行（论坛也常用这两个定位）

我可以按日志把问题收敛到：缺哪个 prerequisites / 选错了哪个工具链 / 哪个 pyconf 需要改。