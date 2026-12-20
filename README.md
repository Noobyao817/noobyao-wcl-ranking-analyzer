# Noobyao's WCL Ranking Analyzer

[English](#english) · [简体中文](#简体中文)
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

1. **下载程序。** 如果仓库的 **Releases（版本发布）** 页面提供 Windows 版 ZIP，请选择需要的语言版本。也可以通过 **Code → Download ZIP** 下载仓库中的版本。简体中文和英文分别打包。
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

- **手动更新或切换语言。** 结束正在进行的扫描，将新版解压到独立目录，运行新目录里的 `Install.bat`。移除旧扩展，加载新版 `BrowserHelper`。中英文版共用扩展 ID 和 Windows 注册信息，请一次只使用一个版本。v1.13.0 需要手动更新。
- **保护个人和团队信息。** 向 GitHub 提交代码时，请使用干净的项目副本。不要提交凭据、原始日志、诊断文件、报告链接或个人导出文件，也不要将它们放进发布包。HTML 战报内含玩家数据和 WCL 链接。
- **清理本机数据。** 桌面端的 **清除缓存** 和 **清除已存凭据** 分别管理评分缓存和 API 凭据。Warlogger 单独管理登录信息。上次上传的链接和目标保存在 `%LOCALAPPDATA%\ForeverRankAnalyzer\quick`。
- **卸载。** 先移除浏览器扩展，再运行 `Uninstall.bat`，最后删除程序目录。已导出的战报和保存的凭据会保留，需要时请单独清理。

本项目为独立开发的工具，内置第三方上传程序 Warlogger。其 MIT 许可证位于 `Noobyao_WCL\warlogger\LICENSE.txt`。


[English](#english) · [简体中文](#简体中文)

**v1.13.0** · Windows x64 · Edge / Chrome · WoW Forever

## English

Analyze every successful boss kill in a **Warcraft Logs Forever** report. Review the whole raid, open one player’s fights, or compare a boss across the team. The Windows companion exports an interactive HTML dashboard, an Excel workbook and a JSON backup.

| What you have | Where to start after setup |
| --- | --- |
| A WCL report link | Open the report and click **Analyze Raid**. |
| One or more original CN combat logs | Open a new tab, click the extension and select **Open quick uploader**. |
| An older dashboard with missing scores | Select **Import an older export** in the extension. |

### Install on Windows

You need 64-bit Windows, Python 3.10 or newer with Tk, and Microsoft Edge or Google Chrome. The installer downloads Python dependencies on the first run.

1. **Get the app.** If the repository has a Windows ZIP under **Releases**, download the edition you want. Otherwise, use **Code → Download ZIP** for the edition in the repository. English and Simplified Chinese are separate builds.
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

- **Update or switch languages manually.** Close active scans, extract the new build into a separate folder and run its `Install.bat`. Remove the previous extension and load the new `BrowserHelper`. Both editions share an extension ID and Windows registration. Use one edition at a time. v1.13.0 has no automatic updater.
- **Keep private data off GitHub.** Use a clean source copy. Keep credentials, raw logs, diagnostics, report links and personal exports out of commits and release files. An exported dashboard contains player data and links to WCL.
- **Clear local data if needed.** In the desktop app, use **Clear cache** and **Clear saved credentials** for the parse cache and API credentials. Warlogger manages its login separately. The last upload link and destination are stored in `%LOCALAPPDATA%\ForeverRankAnalyzer\quick`.
- **Uninstall.** Remove the browser extension, run `Uninstall.bat`, then remove the app folder. Exported reports and stored credentials remain unless cleared separately.

This independent project includes the third-party Warlogger uploader. Its MIT license is included in `Noobyao_WCL\warlogger\LICENSE.txt`.



[English](#english) · [简体中文](#简体中文)
