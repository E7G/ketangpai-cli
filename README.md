# 课堂派 CLI（Rust）

`ktp` 是课堂派网页**学生端只读**客户端。命令名参考 `xuexitong-cli`：用终端或 MCP 查课程、作业、测试、公告和资料；还可以把作业截止时间导入日历。程序不提交作业、不进入测试、不签到、不标记已读。

## Windows 快速开始

解压 Windows x64 包后，在解压目录打开 PowerShell。账号密码登录从 `0.2.0` 开始支持；已发布版本见 [Releases](https://github.com/E7G/ketangpai-cli/releases)。项目只提供命令行与 MCP，不包含 Qt 或桌面程序。

```powershell
.\ktp.exe --demo courses                    # 演示：无需登录，不联网
.\ktp.exe --demo hw                         # 演示：截止看板
.\ktp.exe --demo hw-info 数字电路 1
.\ktp.exe --help
```

## Linux 快速开始

在 [Releases](https://github.com/E7G/ketangpai-cli/releases) 选择 `linux-x64`（`uname -m` 为 `x86_64`）或 `linux-arm64`（`aarch64`）。发布包在 Ubuntu 24.04 上原生构建和测试，使用 glibc 和系统 OpenSSL 3。

```bash
tar -xzf ketangpai-cli-0.6.1-linux-x64.tar.gz  # ARM64 请替换文件名
./ktp --demo hw-info 数字电路 1
./ktp login
```

## 账号密码登录（与学习通版相同的配置方式）

不配置任何文件也可以：执行 `login`，按提示输入本人的手机号（或邮箱）和密码。输入在终端中不可见。

```powershell
.\ktp.exe login
.\ktp.exe courses
.\ktp.exe hw --days 7
```

账号密码来源，优先级从高到低：

1. **MCP `login` 显式参数** `phone` 与 `password`（通常建议工具传空参数 `{}`，改用本机配置）。
2. **环境变量** `KETANGPAI_PHONE` 和 `KETANGPAI_PASSWORD`，两个变量一起设置。
3. **`config.json`**：将 `config.example.json` 复制为 `config.json`，填写 `phone`（手机号或邮箱）和 `password`，放在可执行文件旁。找不到时再查当前工作目录；也可用 `KETANGPAI_CONFIG` 指定路径。

同一个来源必须成对提供账号和密码，不会跨来源拼接。下面是配置文件格式（均为示例值），也兼容将这两个字段放在 `ketangpai` 节点里、使用 `email` 作为账号字段的配置。

```json
{
  "phone": "13800000000",
  "password": "your-password-here"
}
```

`ktp login` 默认保存会话 Token，`ktp login --no-save` 只验证。CLI 与 MCP 共用会话；配置了账号密码时也可直接运行 `ktp courses`：没有会话会自动登录，本地会话过期时会重登并重试当前查询一次。程序不会另行保存账号或密码；自行填写的 `config.json` 是明文文件，已由 `.gitignore` 排除。

会话默认存在 `%LOCALAPPDATA%\ketangpai-cli\session.token`；Linux/macOS 默认 `~/.config/ketangpai-cli/session.token`（尊重 `XDG_CONFIG_HOME`）。可用 `KETANGPAI_TOKEN_FILE` 指定文件。显式设置的 `KETANGPAI_TOKEN` 优先于存盘会话，过期时不会自动改用其他账号。

如果课堂派要求二次验证或扫码，请在[课堂派网页](https://www.ketangpai.com/#/main)完成登录。可从开发者工具 **网络 / Network** 中的 `semesterList` 或 `semesterCourseList` 请求复制 `Token` 请求头的值，然后运行 `ktp login --token` 导入。

## 常用命令

所有查询命令支持 `--json`。不指定学期时跟随课堂派网页，取接口返回的首个可选学期；查过去的学期先用 `semesters`，然后成对指定 `--semester` 与 `--term`。

| 命令 | 用途 |
| --- | --- |
| `ktp whoami` / `ktp semesters` | 查看基本账号信息 / 可选学期 |
| `ktp status --probe` | 查看会话和账号配置是否可用；去掉 `--probe` 不联网 |
| `ktp courses --semester 2025-2026 --term 2` | 查指定学期的课程 |
| `ktp courses --all` | 列出全部可选学期中的课程 |
| `ktp hw --days 7` | 看未来七天、已逾期、无截止和状态未知的作业；已提交/批改的不计入待办 |
| `ktp hw-ls 数字电路` | 查看该课作业及提交状态，支持课程 ID 或唯一关键词 |
| `ktp hw-info 数字电路 1` | 按作业 ID 或从 1 开始的列表序号查看题干正文和附件名 |
| `ktp hw-ls 数字电路 --full --json` | 按列表顺序逐份读取题干和附件信息；不加 `--full` 仅查列表 |
| `ktp hw-download 数字电路 1 --dry-run` | 预览单份作业的教师附件，支持 ID 或序号 |
| `ktp hw-download 数字电路 1 --dir reports` | 下载该作业的附件 |
| `ktp hw-download 数字电路 --all --dir reports` | 批量下载该课程的作业附件 |
| `ktp notice --course 数字电路 --keyword 复习` | 搜课程公告标题，不读取通知中心私信 |
| `ktp notifications --unread --full` | 读取课堂派「通知中心」；按标题、正文或课程名筛选，不标记已读 |
| `ktp exam --course 数据结构` | 查看课程内测验，不是教务处统一考试 |
| `ktp chapters 数字电路` | 查看一层章节目录；用 `--directory ID` 下钻 |
| `ktp chapters 数字电路 --tree --todo` | 按章节展示活动状态和汇总 |
| `ktp progress` | 全学期课程进度总览，未完成多的排前 |
| `ktp progress 数字电路 --todo` | 查看章节活动进度；递归扫描，未知状态单列 |
| `ktp materials 数字电路 --directory ID --keyword 报告 --json` | 查资料名称、附件和网页链接 |
| `ktp materials 数字电路 --find 模板 --depth 3` | 递归搜索资料和附件名，显示所在目录 |
| `ktp download 数字电路 --keyword 报告 --dry-run` | 预览课程里老师明确允许下载的文件 |
| `ktp download 数字电路 --keyword 报告 --dir downloads` | 批量下载课程资料；已存在的同名文件不覆盖 |
| `ktp ics --days 14 -o 作业截止.ics` | 导出将到期的作业，含提前一小时的日历提醒；不覆盖文件 |
| `ktp watch --interval 30` | 前台终端每 30 分钟查询一次，七天截止看板变化才输出；`Ctrl+C` 退出 |
| `ktp watch --all-events --once --json` | 一次性输出截止、作业、测验、根目录资料和通知；去掉 `--once` 则报告轮询变化 |

时间按北京时间显示，日历使用 UTC。`--days` 仅限制未来分组。部分课程失败时，CLI 返回退出码 `3`，JSON 有 `errors`；导出作业日历时遇到课程查询失败则不生成不完整的文件。`chapters` 和 `materials` 只展示当前层；`progress` 与 `download` 支持递归。作业或活动缺少状态时，不猜为已完成或未完成。

通知正文只在课堂派返回时显示，默认最多 160 字；`--full` 上限 4,000 字，并在最多 20 条学校通知上补查正文。某些教学活动只有标题，详情仍需进入网页；工具不会标记已读。

### 章节与资料

- `progress` 汇总课堂派网页返回的互动课件、资料、作业和课程测验状态，不把该汇总等同于学校的成绩或官方必修任务点统计。没有章节的课程会尝试从普通活动标签汇总。可指定 `--directory ID`、`--depth 0–8` 与 `--todo`；全课程模式可用 `--max-courses` 控制范围。
- `download` 默认从根目录（`--directory 0`）扫描两层子目录、最多尝试 20 个附件；可用 `--depth 0–8`、`--max-files 1–100` 或 `--material ID` 控制范围。单个附件上限 256 MiB。外链、未授权或不支持的下载地址会跳过，失败条目单列。`--demo download` 仅允许 `--dry-run`，不会写文件。

### 作业正文与附件

- `hw-info`、`hw-ls --full` 和 MCP `get_homework_detail` 的 `description` 为纯文本，保留段落和换行，不返回原始 HTML。空字符串表示没有独立正文，要求可能在标题、图片或附件里。不会提取附件内的文字。批量查询中详情失败的条目保留列表信息，不带 `description`，同时列入 `errors`。
- `hw-download` 必须指定一份作业或显式传 `--all`。只处理作业详情里的教师附件，不下载答案或学生提交。可先加 `--dry-run` 预览。默认下载目录为 `downloads`，同名文件跳过、不覆盖。每批默认最多尝试 20 个附件，可用 `--max-files 1–100` 修改，单个附件上限 256 MiB。显式禁止下载、无附件或不支持的链接会列为 `skipped`，下载失败返回退出码 3。
- 下载报告沿用资料下载的 JSON 格式：`material` 为作业标题，`name` 为文件名，不输出签名链接。`limited: true` 时可提高上限或按作业分批下载。

### 终端巡检

`watch --all-events` 在终端运行，不依赖 GUI。首轮建立基线，之后报告观察范围内的新增与状态变化；`--once --json` 可供本地调度器调用。课程资料巡检只扫根目录，不遍历整个资料库，也不会打开学习活动。

## MCP（stdio）

在 MCP 客户端中把本机 `ktp.exe` 注册为 stdio command，参数 `mcp`。通用 JSON 示例（替换绝对路径）：

```json
{
  "mcpServers": {
    "ketangpai": {
      "command": "C:/Tools/ketangpai/ktp.exe",
      "args": ["mcp"]
    }
  }
}
```

不需要在 MCP 配置里粘贴 Token。可以先执行同一系统账号下的 `ktp login`，也可以配置环境变量或 `config.json` 后直接查询。将参数换成 `["mcp", "--demo"]` 可离线测试。

| 能力 | MCP 工具 |
|---|---|
| 登录及课程 | `login`、`get_profile`、`list_semesters`、`list_courses` |
| 作业、测验及进度 | `list_homework`、`get_homework_detail`、`get_homework_deadlines`、`list_exams`（课程测验）、`list_chapters`、`get_chapter_progress`、`get_progress_overview` |
| 通知 | `list_notifications`（通知中心）、`list_notices`（课程公告） |
| 资料与文件 | `list_materials`、`find_materials`、`plan_material_download`、`download_material`、`plan_homework_download`、`download_homework` |

`plan_homework_download` 和 `download_homework` 与 `get_homework_detail` 一样传 `course` 和 `homework`（可加 `semester` 与 `term`），每次处理一份作业。`download_homework` 和 `download_material` 默认不写文件，只有本机操作者预设了**已存在的** `KETANGPAI_MCP_OUTPUT_DIR` 才允许保存。工具调用者不能传任意目录，已有文件不会被覆盖。

## 从源码构建

使用最新稳定版 Rust。Windows 使用 MSVC 与 Windows SDK；Linux 使用系统 OpenSSL（如 Debian/Ubuntu 的 `libssl-dev` 和 `pkg-config`）。不需要 Python 或 Node。

```text
cargo build --release --locked
cargo test --locked
cargo run --locked -- --demo hw --json
```

或 `cargo install --path . --locked` 安装 `ktp` 命令。Lockfile 随源码提供。推送与 `Cargo.toml` 版本对应的 `v*` 标签后，GitHub Actions 会分别构建并测试 Windows x64、Linux x64 和 Linux ARM64 包，再将三个平台的二进制包和 `SHA256SUMS.txt` 上传至草稿 Release。源码使用 GitHub 自动提供的压缩包。

## 来源和范围

- [DanMo661/xuexitong-cli](https://github.com/DanMo661/xuexitong-cli/tree/74b843ad4a3439a6ee5ba33f6a3288d9be6ed990)：参考其只读定位、CLI 命令和 MCP 工具设计；不移植其 Python 代码。
- [men-shen/auto-homework-collector](https://github.com/men-shen/auto-homework-collector/blob/7c266cb7f242c1b9f89a81a417539e7aa21c26a7/crawler/crawler.py)：交叉核对课堂派课程与作业查询；请求形状与内容类型还参考了[课堂派公开网页前端](https://www.ketangpai.com/)。这些是网页使用的接口，不等同于有兼容性保证的开放 API。
- MCP 使用 [官方 Rust SDK](https://github.com/modelcontextprotocol/rust-sdk)。

机构迁移版、个性化字段和网页接口变化可能需要适配。只接入课堂派学生端可查询的数据，不提供教务课表、全校统考或个人云盘的替代数据。项目不包含图形悬浮窗、系统托盘或 Qt 依赖。
