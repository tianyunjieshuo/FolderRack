# FolderRack（文件夹助手）

按项目分组管理常用文件夹，一键把一组文件夹在资源管理器里全部打开。
Group your frequently used folders by project and open the whole set in one click.

- 当前版本 / Current version: **V1.3.1**
- 适用系统 / OS: Windows 10 / 11 (x64)
- 界面语言 / Languages: 简体中文 · 繁體中文 · English · Русский · Tiếng Việt · ភាសាខ្មែរ

![主界面 Main window](screenshots/main-dark.png)

![更多工具 → 百分比 More tools → Percentage](screenshots/tools-percentage.png)

## 下载 / Download

| 站点 Site | 地址 Link |
| --- | --- |
| GitHub | https://github.com/tianyunjieshuo/FolderRack/releases |
| Gitee | https://gitee.com/tianyunjieshuo/FolderRack/releases |

下载压缩包解压，双击 `FolderRack.exe` 即可使用，不需要安装，也不需要管理员权限。
Unzip the archive and double-click `FolderRack.exe`. No installation, no administrator rights.

## 功能一览 / Features

- **文件夹分组**：左侧是项目、右侧是文件夹清单，点一下按钮（或按回车）就把整组文件夹全部打开，也可以只开其中一个。
  **Folder groups**: projects on the left, folders on the right; open the whole group in one click (or press Enter), or open a single folder.
- **快速建清单**：添加文件夹、批量粘贴路径、抓取已经打开的文件夹窗口、为项目生成桌面快捷方式。
  **Build a list fast**: pick folders, paste a list of paths, capture open Explorer windows, or make a desktop shortcut for a project.
- **常用文件夹**：独立的一份清单，专门放上传时反复要用的那几个文件夹，可固定到资源管理器「快速访问」。
  **Quick folders**: a separate list for the folders you reopen all the time while uploading; can be pinned to File Explorer's Quick Access.
- **段落排版**：把从公众号 / 网页复制的文章整理成段间空一行的干净段落，支持分类标签，可导入 txt / md / docx / doc，也支持直接拖入文件。
  **Paragraph formatter**: turns an article copied from WeChat or the web into clean paragraphs with a blank line between them; supports category tags and importing txt / md / docx / doc by button or drag-and-drop.
- **文字与图片排版**：把带图文章从公众号编辑器搬到今日头条，保留文字与图片顺序，去掉多余空段。
  **Text & image formatter**: moves an illustrated article from the WeChat editor to Toutiao, keeping text and image order while dropping the extra empty paragraphs.
- **更多工具**：灵感速记、计算器、待办提醒、闹钟、百分比、上传完成提醒、常用文件夹。
  **More tools**: quick notes, calculator, to-do reminders, alarm, percentage, upload-finished alert, quick folders.
- **界面**：深色（暗夜橙）/ 浅色两套外观，六种界面语言，切换后自动记住。
  **Look & feel**: dark (Ember) and light themes, six UI languages, remembered automatically.
- **托盘与单实例**：点 × 隐藏到系统托盘继续后台运行；重复启动不会开出第二个窗口，而是把已有窗口唤回前台。
  **Tray & single instance**: × hides to the system tray; launching again brings the existing window back instead of opening a second one.
- **作者支持卡片**：标题右侧一个「隐藏 / 显示」按钮，一键收起或恢复二维码与联系方式。
  **Support card**: one Hide / Show button collapses or restores the QR codes and contact line.
- **作者主页**：GitHub / Gitee / 抖音 / 微信 / X，每一项都能「直达」或「复制」链接。
  **Author links**: GitHub / Gitee / Douyin / WeChat / X, each with Open and Copy.

## 更新日志 / Changelog

**V1.3.1** — 首个公开版本 / first public release

- 百分比工具改用中性表述：「增加 / 减少」「幅度」「上调后 / 下调后」。
  The percentage tool now uses neutral wording: Up / Down, Change, After up / After down.
- 「支持作者」卡片新增单个「隐藏 / 显示」按钮，收起后二维码与联系方式整块隐藏，状态自动记住。
  The support card gains a single Hide / Show button that collapses the QR codes and contact line, and remembers its state.
- 「作者主页」卡片补充 X 主页入口。
  The author links card now includes X.
- 优化启动速度与页面切换流畅度。
  Faster start-up and smoother page switching.

## 说明 / Notes

- 单文件便携版：解压即用，不写系统目录；项目配置与清单保存在 exe 同目录，换电脑连同 exe 一起拷走即可。
  Portable single executable: writes nothing to system folders. Configuration files live next to the exe — copy the folder to move everything to another PC.
- 完整使用说明随压缩包内的 `使用说明.txt` 提供；本仓库只放可执行文件、简要说明与截图。
  The full user guide ships as `使用说明.txt` inside the release archive. This repository only hosts the executable, a short overview and a few screenshots.
- 首次运行如出现「Windows 已保护你的电脑」，点「更多信息」→「仍要运行」（本程序未购买数字签名证书）。
  If SmartScreen appears on first run, choose "More info" → "Run anyway".
- 界面默认简体中文，可在「语言 / Language」里切换其他语言。
  The UI starts in Simplified Chinese; other languages can be chosen from "语言 / Language".

## 校验 / Verify

每个发布附件都附有 `SHA256SUMS.txt`，下载后可比对：
Each release ships a `SHA256SUMS.txt`; compare it after downloading:

```powershell
Get-FileHash .\FolderRack.exe -Algorithm SHA256
```

## 作者 / Author

天光云影解说　·　**作者保留本软件的全部权利。**

Sky Shadow Commentary · The author reserves all rights to this software.

微信 zhensan688 ｜ QQ 1660106432　·　WeChat zhensan688 | QQ 1660106432