# Noobyao's WCL Ranking Analyzer

[English](#english) · [简体中文](#简体中文)

**v1.14.0** · Windows x64 · Edge / Chrome · WoW Forever

[下载最新正式版 · Download latest release](https://github.com/Noobyao817/noobyao-wcl-ranking-analyzer/releases/latest)

## 简体中文

这是一款用于**魔兽世界时光服（Warcraft Logs Forever）**的团队战报分析工具。它会汇总报告中所有已击杀的首领，方便你查看全团表现、逐场对比队员，或查看某位玩家的战绩。Windows 桌面端会导出交互式 HTML 战报、Excel 工作簿和 JSON 备份。

特别感谢抠脚的猎人们群里全体群员，尤其 Ziyu自乐 以及 呸呸沛 两位提供的浏览器插件的想法，插件分析过程中会一直打开log的页面。别怕，你的电脑没中毒。

| 手上的资料 | 安装后从这里开始 |
| --- | --- |
| 已有 WCL 报告链接 | 打开报告，点击右下角的 **分析全团**。 |
| 一份或多份国服原始战斗日志 | 新建浏览器标签页，点击扩展，选择 **打开快速上传**。 |
| 缺少部分评分的旧战报 | 在扩展首页选择 **导入旧报表**。 |

### 首次安装

需要 64 位 Windows、带 Tk 的 Python 3.10 或更高版本，以及 Microsoft Edge 或 Google Chrome。首次安装需要联网下载 Python 依赖。

1. **下载程序。** 前往 [Releases](https://github.com/Noobyao817/noobyao-wcl-ranking-analyzer/releases/latest)，展开 **Assets**。中文版请选择文件名以 `_zh-CN_Windows.zip` 结尾的安装包，英文版请选择以版本号加 `_Windows.zip` 结尾的安装包。跳过 GitHub 自动生成的 Source code 压缩包。
2. **完整解压。** 找到包含 `Install.bat` 的 `Noobyao_WCL` 文件夹，放在固定位置。浏览器每次运行扩展时都会用到这个目录。
3. **运行 `Install.bat`。** 等待程序为当前 Windows 用户注册桌面端。已有的 WCL API 凭据可以继续使用。
4. **设置 API 凭据。** 如果尚未保存凭据，运行 `Start_Windows.bat`，点击 **创建 API 客户端**，按 WCL 页面提示操作。将客户端 ID（Client ID）和客户端密钥（Client Secret）填入桌面端，点击 **立即保存**。如果已有报告，请将链接粘贴到 **报告链接** 栏，再点击 **测试连接**。测试需要报告链接，首次上传前可以先跳过。
5. **加载浏览器扩展。** 在地址栏输入 `edge://extensions` 或 `chrome://extensions`，开启 **开发者模式**，点击 **加载已解压的扩展程序**，选择包含 `manifest.json` 的 `Noobyao_WCL\BrowserHelper` 文件夹。将扩展固定到工具栏，刷新已打开的 WCL 报告页。

**为什么有几处需要登录？** API 凭据用于读取报告。浏览器登录状态决定你能看到哪些网页表格。Warlogger 负责上传日志。已有报告链接时，可以跳过 Warlogger 登录。

### 分析已有的 WCL 报告

1. 在 `forever.warcraftlogs.com` 打开报告，点击右下角的 **分析全团**。也可以从新标签页打开扩展，粘贴报告链接，再点击 **分析全团**。
2. 保留分析进度页和 WCL 报告页。扩展会为输出和坦克读取 **伤害量（Damage Done）**，为治疗读取 **治疗量（Healing Done）**。若 WCL 要求登录或人机验证，请在报告页完成。
3. 查看 **主职责评分覆盖**。例如，**18 / 20** 表示 20 条玩家参战记录中已有 18 条对应职责的评分。若读取停滞，请检查 WCL 页面，再点击 **重试当前表格**。选择 **跳过当前表格** 会保留空缺。选择 **立即导出** 会提前结束网页采集，完成已开启的排名查询后保存结果。

导出后会自动打开战报。选择首领可以比较全团表现，点击玩家名可以查看个人战绩，点击表头可以排序。点击 **重置筛选** 返回全团视图。中文版还支持用中文职业或专精搜索，例如“猎人”或“生存”。

### 国服日志一键转换、上传和分析

> **上传前请确认**　快速上传会创建一份标明地区已修改的 WCL 报告。报告仅限链接访问，任何拿到链接的人都能查看。请先取得分享许可，遵守 WCL 规则，修改过的副本仅用于团队分析。WCL 可能拒绝这类日志。

1. 先在游戏中停止记录战斗日志。新建浏览器标签页，点击扩展，选择 **打开快速上传**。如果默认浏览器已装好扩展，也可直接运行 `Quick_Upload.bat`。
2. 首次使用时点击 **登录 Warlogger**。根据下方运行记录填写实际的上传地区和目标 ID。只有在 Warlogger 提供个人日志选项时才填 `-1`。上传成功后程序会记住目标。
3. 点击 **选择日志…**，选择原始 `.txt` 文件。要合并成一份报告，可同时选中来自同一记录者、时间段互不重叠的多个文件。
4. 核对上传目标后，点击一次 **国服转台服（CN → TW）并上传分析**。等待 WCL 处理报告时，请保持浏览器打开。

程序只会在临时副本中，把引号内角色名末尾的 `-PvP-CN` 和 `-PvE-CN` 改为对应的 TW 后缀，原文件保持不变。任一文件没有匹配的后缀，整批任务都会在上传前停止。如果已有 TW 副本或需要上传未经修改的原始日志，请运行 `Start_Windows.bat`，选择 **高级上传**。修改过地区的副本要勾选相应声明。

**已经上传成功？** 点击 **分析上次上传的报告** 或 **重新分析** 即可。如果上传时中断，请先在 WCL 检查是否已有报告，避免重复上传。

### 查看战报和理解评分

将 `%USERPROFILE%\Noobyao WCL Reports` 粘贴到文件资源管理器的地址栏，打开对应报告编号的文件夹，再选择最近一次扫描的子目录。建议将 `.raid-data.json` 备份与 `.html` 战报、`.xlsx` 工作簿一起保留。

| 报表字段 | 含义 |
| --- | --- |
| **评分（Parse %）** | WCL 给出的单场表现百分位。横线表示暂无数据，实际返回的 0 分会保留。 |
| **WCL 排名 / 排名百分位** | WCL 返回的名次和排名百分位。私密报告中的名次仅供参考。 |
| **世界预估排名** | 缺少 WCL 名次时，根据可见榜单中同职业、同职责的成绩估算。例如 `≥2,001` 表示第 2,001 名或更靠后。 |
| **世界第一** | 在已获取的可比榜单中，能核实的最高 DPS 或 HPS。如果无法核实则留空。 |
| **与第一名之比** | 个人每秒数值除以第一名的每秒数值。例如你打出 900 DPS，第一名为 1,000 DPS，你就达到了第一名的 90%。单场评分可能是另一个数值。 |

世界排名对比会合并同职业的输出专精，坦克和治疗各自单独比较。例如，防战只与其他战士坦克比较 DPS。治疗则按同职业治疗的 HPS 比较。

### 排查问题和补齐评分

| 遇到的问题 | 解决方法 |
| --- | --- |
| 扩展连不上桌面端 | 从当前使用的程序目录运行 `Install.bat`，重新加载对应扩展并刷新 WCL。检查 API 凭据是否保存成功。 |
| 只能看到自己的评分 | 在 WCL 打开一场首领击杀，查看伤害或治疗表格的 Parse % 列是否显示全团评分。完成验证后重试当前表格。 |
| 评分看起来没有更新 | 下次扫描前取消勾选 **复用已保存的网页评分**，重新读取网页。 |
| 扫描时间过长 | 下次扫描前关闭 **世界排名和世界第一**。扩展默认对已知评分低于 75% 的记录跳过缺失名次的推算，但仍可能查询世界第一。 |

补录旧战报时，依次选择 **导入旧报表** → 打开完整 HTML 或 `.raid-data.json` → **读取缺失表格** → **保存网页报表**。如需同步更新 Excel，运行 `Start_Windows.bat`，点击 **补齐缺失评分…**，载入刚保存的战报，再点击 **保存更新后的报表**。

### 更新、隐私与卸载

**从 v1.13 或更早版本升级**　先结束所有扫描和上传。将新版完整解压至新目录，运行新版 `Install.bat`。移除旧扩展，按上方第 5 步加载新目录里的 `BrowserHelper`，刷新 WCL 标签页。保留原目录以便恢复。中英文版共用扩展 ID 和 Windows 注册信息，请只启用一个版本。切换语言时也请按此步骤操作。

**从 v1.14 开始**　自动更新默认开启。启动桌面端、快速上传器，或关闭旧分析页后点击扩展图标、点击 WCL 上的“分析全团”时，程序会检查 GitHub 最新正式版，每 6 小时最多检查一次。有任务运行时延后更新。上传完成后的自动跳转会优先进入分析流程。

- **立即更新。** 关闭其他分析窗口，运行 `Update_Settings.bat`，选择 **检查并安装**。也可以从桌面端的 **版本更新…** 或扩展首页的 **检查并安装更新** 进入。浏览器中显示的两个版本号应一致。
- **启用新版扩展。** 更新器会同时替换同一语言的桌面端和扩展。关闭所有旧分析页后点击扩展图标，扩展会尝试自动重新加载。刷新已打开的 WCL 页。若版本仍不一致，请到 `edge://extensions` 或 `chrome://extensions` 点击 **重新加载**，并核对加载目录。
- **回退或暂停。** 运行 `Update_Settings.bat` 可关闭自动更新，或点击 **回退版本** 恢复最近一次备份。回退会暂停自动更新。请保留安装目录内的 `.updates` 文件夹。首次从旧版手动安装时没有自动备份。
- **更新安全。** 更新器信任本仓库的正式发布者。通过 HTTPS 获取正式版，并根据 GitHub 提供的 SHA-256、文件清单、语言、版本和扩展身份进行校验。校验失败时保留原版本。启动器、依赖或浏览器权限发生变化时可能需要手动安装。更新检查无需 WCL 密钥，不会将战斗日志、报告链接或凭据发送至 GitHub。
- **扩展存储。** 更新后若要继续打开刚才选择的战报，扩展会在本机暂存报告编号、时间和目标版本，重载后读取并删除，超过 90 秒不会继续打开。更新器不会保存一次性上传凭证。
- **保护个人和团队信息。** 向 GitHub 提交代码时，请使用干净的项目副本。不要提交凭据、原始日志、诊断文件、报告链接或个人导出文件，也不要将它们放进发布包。HTML 战报内含玩家数据和 WCL 链接。
- **清理本机数据。** 桌面端的 **清除缓存** 和 **清除已存凭据** 分别管理评分缓存和 API 凭据。Warlogger 单独管理登录信息。上次上传的链接和目标保存在 `%LOCALAPPDATA%\ForeverRankAnalyzer\quick`。
- **卸载。** 先移除浏览器扩展，再运行 `Uninstall.bat`，最后删除程序目录。已导出的战报和保存的凭据会保留，需要时请单独清理。

本项目为独立开发的工具，内置第三方上传程序 Warlogger。其 MIT 许可证位于 `Noobyao_WCL\warlogger\LICENSE.txt`。


[English](#english) · [简体中文](#简体中文)


## English

Analyze every successful boss kill in a **Warcraft Logs Forever** report. Review the whole raid, open one player’s fights, or compare a boss across the team. The Windows companion exports an interactive HTML dashboard, an Excel workbook and a JSON backup.

| What you have | Where to start after setup |
| --- | --- |
| A WCL report link | Open the report and click **Analyze Raid**. |
| One or more original CN combat logs | Open a new tab, click the extension and select **Open quick uploader**. |
| An older dashboard with missing scores | Select **Import an older export** in the extension. |

### Install on Windows

You need 64-bit Windows, Python 3.10 or newer with Tk, and Microsoft Edge or Google Chrome. The installer downloads Python dependencies on the first run.

1. **Get the app.** In [Releases](https://github.com/Noobyao817/noobyao-wcl-ranking-analyzer/releases/latest), expand **Assets**. For English, choose the ZIP ending in the version number and `_Windows.zip`. For Simplified Chinese, choose `_zh-CN_Windows.zip`. Skip GitHub’s automatic Source code archives.
2. **Extract the entire ZIP.** Open the `Noobyao_WCL` folder containing `Install.bat`. Keep it in a permanent location. The browser uses this folder each time it runs.
3. **Run `Install.bat`.** Wait for the Windows companion to register for your user account. If the installer finds saved WCL API credentials, you can reuse them.
4. **Set up API access.** If prompted, open `Start_Windows.bat`, choose **Create API client**, and follow the WCL prompts. Enter the **Client ID** and **Client Secret** in the desktop app. Click **Save now**. If you have a report, paste its URL into **Report URLs** and click **Test connection**. The test requires a URL, so you can skip it until your first upload.
5. **Load the extension.** Enter `edge://extensions` or `chrome://extensions` in the address bar. Enable **Developer mode**, choose **Load unpacked**, and select `Noobyao_WCL\BrowserHelper`, the folder containing `manifest.json`. Pin the extension and refresh any open WCL report tabs.

**Which login do I need?** The API client lets the app read reports. Your browser session lets the extension see the tables you can access. Warlogger sign-in is only needed for uploads. You can skip it if you already have a report link.

### Analyze an existing report

1. Open a report on `forever.warcraftlogs.com` and click **Analyze Raid** at the bottom right. Alternatively, click the extension from a new tab, paste the report URL and select **Analyze Raid**.
2. Keep both the progress tab and the WCL tab open. The extension reads **Damage Done** for damage dealers and tanks, and **Healing Done** for healers. Complete any sign-in or verification on WCL.
3. Watch **Main-role parses**. For example, **18 / 20** means 18 of 20 player–fight records have the relevant score. If a table stalls, check the WCL tab and choose **Retry table**. **Skip table** leaves unresolved scores blank. **Export now** ends table collection early and proceeds to any enabled ranking checks.

The dashboard opens after export. Select a boss to compare the raid, click a player to see their fights, or click a column heading to sort. **Reset filters** restores the full report.

### Convert, upload and analyze CN logs

> **Before uploading** — Quick upload creates an **unlisted** WCL report marked as region-edited. Anyone with the link can view it. Only upload logs you have permission to share. Follow WCL rules and use edited copies for analysis only. WCL may reject them.

1. Stop combat logging in the game. From a new tab, click the extension and choose **Open quick uploader**. You can also run `Quick_Upload.bat` if your default browser has the extension.
2. On first use, click **Sign in with Warlogger**. Enter the actual upload region and destination shown in its activity log. Use `-1` for personal logs only if offered. A successful upload saves the destination.
3. Click **Choose logs…** and select the original `.txt` file. To merge sessions into one report, select multiple files from the same logger with no overlapping time ranges.
4. Check the destination, then click **Convert CN → TW, Upload & Analyze** once. Leave the browser open while WCL processes the report.

The uploader changes only quoted player-name suffixes ending in `-PvP-CN` or `-PvE-CN` on temporary copies. Original files stay unchanged. If any selected file has no matching suffix, the whole batch stops before upload. For an existing TW copy or an unmodified log, use **Advanced upload** in `Start_Windows.bat` and declare any region edits.

**Already uploaded?** Use **Analyze last upload** or **Run again**. If an upload was interrupted, check your WCL reports before sending the files again.

### Read the results

For an extension scan, paste `%USERPROFILE%\Noobyao WCL Reports` into File Explorer. Open the folder for the report code, then the newest run. Keep the `.raid-data.json` backup alongside the `.html` and `.xlsx` files.

| Column | Meaning |
| --- | --- |
| **Parse %** | WCL’s percentile for that performance. A dash means unavailable. A real zero is preserved. |
| **WCL rank / Rank %** | The place and ranking percentile returned by WCL, when available. Private report placements are hypothetical. |
| **World fallback** | An estimated placement in the visible same-class, same-role leaderboard when a WCL rank is missing. `≥2,001` means 2,001st or farther down. |
| **Rank 1** | The highest verified comparable DPS or HPS in the returned leaderboard. It stays blank when the top score cannot be verified. |
| **% of #1** | Your output divided by that benchmark. For example, 900 DPS against 1,000 DPS gives 90% of the leader’s output. Your Parse % can be different. |

World comparisons combine DPS specializations within a class and keep tanks and healers separate. A Protection Warrior’s DPS is compared with other Warrior tanks. Healers are compared by HPS.

### Fix a scan or recover missing scores

| Symptom | What to try |
| --- | --- |
| The extension cannot connect | Run `Install.bat` from the active app folder. Reload the matching extension and refresh WCL. Confirm the API credentials are saved. |
| Only your own score appears | Open a single kill on WCL. Check that the full raid’s **Parse %** column is visible in the relevant damage or healing table. Finish verification and retry that table. |
| Scores look outdated | Turn off **Reuse saved website parses** before starting another scan. |
| The scan is slow | Turn off **World ranks + Rank 1** for the next scan. By default, a known parse below 75% skips the missing-rank lookup, while the Rank 1 benchmark may still be queried. |

To repair a saved report, choose **Import an older export** → select the full HTML dashboard or `.raid-data.json` → **Read missing tables** → **Save dashboard**. For a refreshed Excel file, open `Start_Windows.bat`, choose **Recover missing parses…**, load the saved dashboard and click **Save updated dashboard**.

### Updates, privacy and removal

**Coming from v1.13 or earlier?** Finish any scans and uploads. Extract the new ZIP into a separate folder, run its `Install.bat`, remove the old extension and load the new `BrowserHelper` as in step 5. Refresh WCL tabs. Keep the old folder for recovery. Use the same steps to switch languages. Both editions share the same extension ID and Windows registration, so use one at a time.

**Starting with v1.14**, automatic updates are on by default. Launching the desktop app or quick uploader, or clicking the toolbar icon or **Analyze Raid** with old analyzer tabs closed, checks GitHub’s latest stable release at most once every six hours. Active sessions defer installation. A quick upload goes straight to its report without waiting for an update.

- **Check now.** Close other analyzer windows and run `Update_Settings.bat` → **Check and install**. You can also use **Updates…** in the desktop app or **Check and install updates** on the extension home page. Both version numbers should match.
- **Activate the extension.** Both components update in the same folder and language. Close old analyzer tabs and click the toolbar icon to let the extension reload automatically. Refresh open WCL reports. If versions still differ, use **Reload** in `edge://extensions` or `chrome://extensions` and check the loaded folder.
- **Pause or roll back.** Open `Update_Settings.bat` to turn off automatic updates or use **Roll back** to restore the previous backup. Rolling back pauses automatic updates. Keep the `.updates` directory. The initial manual upgrade has no automatic backup.
- **Update security.** The updater trusts this repository’s release publishers. It downloads over HTTPS and checks GitHub’s SHA-256 digest, the file inventory, language, version and extension identity. A failed verification keeps the installed build. Launcher, dependency or browser permission changes may require a manual upgrade. The check sends no WCL secrets, logs or report links to GitHub.
- **Extension storage.** To reopen the selected report across an extension reload, the extension temporarily saves the report code, time and target version locally. It removes the entry on reload and ignores requests older than 90 seconds. The updater never stores upload tickets.
- **Keep private data off GitHub.** Use a clean source copy. Keep credentials, raw logs, diagnostics, report links and personal exports out of commits and release files. An exported dashboard contains player data and links to WCL.
- **Clear local data if needed.** In the desktop app, use **Clear cache** and **Clear saved credentials** for the parse cache and API credentials. Warlogger manages its login separately. The last upload link and destination are stored in `%LOCALAPPDATA%\ForeverRankAnalyzer\quick`.
- **Uninstall.** Remove the browser extension, run `Uninstall.bat`, then remove the app folder. Exported reports and stored credentials remain unless cleared separately.

This independent project includes the third-party Warlogger uploader. Its MIT license is included in `Noobyao_WCL\warlogger\LICENSE.txt`.



[English](#english) · [简体中文](#简体中文)

---

## 发布新版 · Publishing a release

<details>
<summary>维护者说明 · Maintainer instructions</summary>

### 简体中文发布步骤

1. **首次发布**　打开 [新建版本发布](https://github.com/Noobyao817/noobyao-wcl-ranking-analyzer/releases/new)，在 main 分支创建标签 `v1.14.0`。标题可用 `Noobyao WCL v1.14.0 · 自动更新 / Automatic updates`。
2. **添加安装包**　将下面两个原始 ZIP 一起拖入附件区。保持文件名不变，避免系统在末尾加上 `(1)`。将此版本设为最新正式版，取消勾选预发布，再点击 **Publish release**。仅上传到 Code 文件列表不会触发更新。
3. **以后更新**　分别解压上次两种语言的干净发布包，在未运行安装程序的副本上修改源码。进入各自的 `Noobyao_WCL` 目录，用终端运行 `py -3 build_release.py 1.14.1`（示例）。脚本会在上级目录生成新 ZIP，写入对应版本号并重新生成校验清单。此脚本只打包 `release.json` 已列出的文件，新增或移除程序文件时同步修改清单。请勿打包个人数据。
4. **验证和发布**　检查两种语言、扩展和导出结果。使用新版本号创建新标签，附上两个新包并发布。正式发布会使已开启自动更新的用户收到程序代码，请保护 GitHub 账号并限制发布权限。

### English release steps

1. **First release.** Open [Draft a new release](https://github.com/Noobyao817/noobyao-wcl-ranking-analyzer/releases/new). Create the tag `v1.14.0` on main. Suggested title **Noobyao WCL v1.14.0 · 自动更新 / Automatic updates**.
2. **Attach both original ZIPs** listed below. Keep their exact names and remove any browser-added `(1)` suffix. Leave pre-release unchecked, set as latest and click **Publish release**. Uploads to the Code tab alone will never trigger an update.
3. **Future releases.** Edit clean, uninstalled source copies extracted from the previous English and Chinese packages. In each `Noobyao_WCL` folder, run `py -3 build_release.py 1.14.1` with the new version. This builds the ZIP in the parent folder with synchronized versions and a fresh inventory. The tool packages only paths listed in `release.json`. Adjust that list for added or removed files. Review the files for private data.
4. **Test both editions**, including the extension and exports. Create a fresh matching tag, attach both new ZIPs and publish. Protect the GitHub account and restrict release access because users with updates enabled will run the published code.

| v1.14.0 | Release asset |
| --- | --- |
| 简体中文 | `Noobyao_WCL_Ranking_Analyzer_v1.14.0_zh-CN_Windows.zip` |
| English | `Noobyao_WCL_Ranking_Analyzer_v1.14.0_Windows.zip` |

</details>
