<div align="center">
  <img src="assets/banner.svg" alt="鲲鹏恒控之SCADA —— 会用 AI 帮你搭画面的工控组态软件" width="860">
</div>

**鲲鹏恒控之SCADA**是一个工业 HMI / SCADA 上位机组态软件:在编辑器里搭画面、连设备、配点表、写脚本,然后一键编译成可以交付客户现场的可运行程序。

> <img src="assets/icons/info.svg" width="16" height="16" alt=""> 本仓库**只放发行文件** —— 不开源、不含源代码,软件下载即用。
> 安装包按平台分别上传在 [Releases](../../releases) 页;现阶段**免费非商用**,商用须书面授权,详见 [LICENSE.md](LICENSE.md)。

---

## <img src="assets/icons/download.svg" width="19" height="19" alt=""> 下载安装包

**安装包统一放在 [Releases](../../releases) 页,按平台分别上传**(Windows / Linux…):进入对应的版本,选你使用的平台下载。
官网下载中心:<https://kphk.top/downloads>。

| 版本 | 发行日期 | 平台 |
|---|---|---|
| [**v0.91(最新)**](../../releases/tag/v0.91) | 2026-12-30 | Windows(x64,免安装绿色包) |
| [v0.7](../../releases/tag/v0.7) | 2026-10-29 | Windows(x64,免安装绿色包) |
| [v0.6](../../releases/tag/v0.6) | 2026-10-19 | Windows(x64,免安装绿色包) |
| [v0.5](../../releases/tag/v0.5) | 2026-10-12 ~ 10-17 | Windows(x64,免安装绿色包) |

> 每个版本的附件按平台列在它的发布页里:点上面的版本名进入,选你使用的平台下载;更早的版本也在 [Releases](../../releases) 页。

## <img src="assets/icons/zap.svg" width="19" height="19" alt=""> 快速开始

1. 在 [Releases](../../releases) 页选择你的平台,下载对应安装包(v0.91 的 Windows 附件为 `v0.91.zip`);
2. 解压到一个**可写**目录(如 `D:\鲲鹏恒控`)—— 不要放 `C:\Program Files` 下;
3. 双击「组态编辑器.exe」出现小圆形启动器:左键拖动,右键展开菜单,可选择**窗口模式**或默认浏览器中的**浏览器编辑模式**,并设置浏览器端口;两种模式都能编辑画面和工程。随包示例工程(楼宇窗户集中控制)开箱即跑。

目标机**无需预装 .NET**。窗口模式需要 **WebView2 运行时**(Windows 11 一般已自带;Windows 10 打开后白屏,按《使用说明.txt》装一次即可,全机一次以后不用再装);浏览器模式使用系统真实浏览器,由随包原生宿主提供本机服务,不创建 WebView2 控件。
解压步骤、目录说明、MCP 外部 AI 连接方法,见 [使用说明.txt](使用说明.txt)。

## <img src="assets/icons/grid.svg" width="19" height="19" alt=""> 主要能力

| 能力 | 说明 |
|---|---|
| <img src="assets/icons/layout.svg" width="17" height="17" alt=""> **画面组态** | 拖拽式编辑,编辑态与运行态同一套渲染器,所见即所得;图片裁剪、图形布尔运算 |
| <img src="assets/icons/shapes.svg" width="17" height="17" alt=""> **海量图元与样式** | 106 个工业符号 + 44 个基础图形 + 80 个工业特效(含冷却塔白汽、管道破口喷漏、焊接火花等 13 个现场动效),按钮多套风格、可自定义 SVG 皮肤,母版、单选组、页签、分页器、配方表 |
| <img src="assets/icons/cpu.svg" width="17" height="17" alt=""> **多协议通信** | Modbus TCP/RTU(汇川 / 台达 / 信捷 / 永宏 / 施耐德等品牌档)、西门子 S7、三菱 MC、欧姆龙 FINS、松下 Mewtocol,网口 + 串口;自写协议包可作插件导入,不改主程序 |
| <img src="assets/icons/code.svg" width="17" height="17" alt=""> **点表与脚本** | 引导式建点,CSV/JSON 导入导出,多种数据类型;完整 C# + 易语言式简写两种写法,15 类函数库 176 个函数,保存前编译校验、代码提示 |
| <img src="assets/icons/bell.svg" width="17" height="17" alt=""> **报警 / 历史 / 报表 / 趋势** | 四级限值报警、一键确认;SQLite 历史库;配方下发与回读;历史与报警报表;分页器可直接关联实时数据表;趋势曲线每笔绑点 |
| <img src="assets/icons/cursor.svg" width="17" height="17" alt=""> **触屏可用** | 触摸屏工控机上,菜单、元件拖动、右键二级菜单、表格列宽、点动按钮、双击操作均已适配 |
| <img src="assets/icons/sparkle.svg" width="17" height="17" alt=""> **AI 深度集成** | 内置 AI 助手一句中文改画面、绑点、建点,支持只读分析、逐批批准写入和流式对话;外部 AI(Claude / Cursor)经 MCP 直接组态,一次暴露 136 个工具;教学式回放,看着 AI 一步一步操作 |
| <img src="assets/icons/package.svg" width="17" height="19" alt=""> **交付** | 整工程导出、加密运行包、一键编译发布(绿色压缩包 / 安装引导包,升级不覆盖现场数据);运行程序可选全屏 / 窗口 / 浏览器访问三种模式;可编译出 Linux 运行程序,目标机免装运行时 |

## <img src="assets/icons/image.svg" width="19" height="19" alt=""> 界面预览

<table>
  <tr>
    <td align="center"><img src="assets/shots/editor-full.png" alt="编辑器全貌:左侧工程树、中间画面、右侧图元库与实时变量、底部 AI 助手" width="860"></td>
  </tr>
  <tr>
    <td align="center"><sub>编辑器 · 组态开发环境(随包示例:楼宇智能窗户集中控制)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/shots/tags-table.png" alt="点表配置:64 个采集点,含类型 / 通道 / 设备 / 地址 / 单位 / 量程" width="425">&nbsp;&nbsp;<img src="assets/shots/ai-assistant.png" alt="AI 助手对话:用户用中文要求修改,AI 调用工具改好并汇报" width="425"></td>
  </tr>
  <tr>
    <td align="center"><sub>点表 · 64 个采集点一屏看全</sub>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<sub>AI 助手 · 一句话改画面</sub></td>
  </tr>
</table>

## <img src="assets/icons/file-text.svg" width="19" height="19" alt=""> 每个版本改了什么

看 [更新日志.md](更新日志.md):每个版本新增了什么、改好了什么,**最新版本在最上面** —— 拿到新包先看最上面那节,就知道这次值不值得更新。

**最新 v0.9.1(2026-12-11)一句话**:工业特效扩至 80 个,分页器可直接关联实时表,内置 AI 支持只读分析、逐批批准和流式对话;集中修复容器、母版、全局浮窗、输入写回、趋势、配方和电气仿真之间的联动问题。浏览器编辑模式现在可以直接编辑画面和工程。

## <img src="assets/icons/monitor.svg" width="19" height="19" alt=""> 系统要求

- Windows 10(1607)及以上 / Windows 11,**64 位**;
- 窗口模式需要 WebView2 运行时(Windows 11 一般自带;Windows 10 按《使用说明.txt》安装);浏览器模式使用系统浏览器;
- 解压到**可写**目录(如 `D:\鲲鹏恒控`),不要放在 `C:\Program Files` 下 —— 编辑器要在工程目录里写画面、点表、账号库。

## <img src="assets/icons/book-open.svg" width="19" height="19" alt=""> 文档与支持

- 官网:<https://kphk.top>
- 在线手册(界面使用手册 / 程序集使用手册):<https://kphk.top/docs>
- 更新日志:[更新日志.md](更新日志.md)(本仓库,随版本更新)
- 使用说明:[使用说明.txt](使用说明.txt)(解压、目录说明、MCP 连接、常见问题)
- 许可协议与免责声明:<https://kphk.top/legal/license> · <https://kphk.top/legal/disclaimer>
- 微信公众号:**鲲鹏恒控**;QQ:**2840641003**;技术分享群:**1127355219**

## <img src="assets/icons/shield-check.svg" width="19" height="19" alt=""> 许可

本仓库及其中分发的软件**保留所有权利**,不是开源项目。现阶段免费非商用,商用须书面授权,
完整条款见 [LICENSE.md](LICENSE.md) 与官网《鲲鹏恒控之SCADA 软件许可协议》。

---

<details>
<summary>维护备注:怎么发一个新版本(访客可忽略)</summary>

1. 在开发仓库跑「打包发布.cmd」,得到 `鲲鹏恒控vX.Y.zip`(约 200MB,别提交进任何 git 仓库);
2. 更新开发仓库 `release/更新日志.md`(最新版本写在最上面),并把同一份内容同步到官网 `网站/changelog.md`;
3. 拷一份最新的《更新日志.md》《使用说明.txt》到本仓库,替换旧副本;
4. 到 GitHub 仓库页 → **Releases** → Draft a new release:Tag 填 `vX.Y`(必须和上面下载表的跳转链接一致,否则版本名点进去 404),
   标题「鲲鹏恒控之SCADA vX.Y」,把**各平台**的安装包分别作为附件上传(Windows 绿色包 zip、Linux 运行包…),发布说明粘更新日志对应一节。
   **发行包约 200MB,别提交进 git**:GitHub 禁止 >100MB 的文件进仓库(推送直接被拒),走 Release 附件上传不吃这个限制(单个附件最大 2GB)。
   发布说明里跳转官网文档一律用绝对地址(发布页里相对链接会 404):

   > **鲲鹏恒控之SCADA vX.Y** —— 按平台下载:Windows 用户在下方附件里选 `vX.Y.zip`,Linux 用户选对应运行包;解压即用,随包附《使用说明.txt》。
   >
   > - 这个版本改了什么:<https://kphk.top/changelog>(最新一节即 vX.Y)
   > - 在线手册:界面使用手册 / 程序集使用手册 —— <https://kphk.top/docs>
   > - 官网:<https://kphk.top> · 许可协议与免责声明:<https://kphk.top/legal/license>
   > - 本软件免费非商用,商用须书面授权;更早的版本见本仓库 [Releases](https://github.com/a1amoumotoproject/kphk/releases) 页。

5. 更新本页「下载安装包」的版本表(版本 / 日期 / 平台),提交并推送本仓库。

本仓库的 `.gitignore` 已忽略 `*.zip`:万一安装包被复制进本目录,它不会被提交
(真提交会被 GitHub 直接拒绝)。若改用对单文件大小没有限制的自建 git 服务,可删掉这一条,把包直接放进仓库。

</details>
