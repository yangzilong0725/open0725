# AGENTS.md — 给 AI Agent 的说明

这个仓库是仓库主人的免费算力仓库。任何 AI agent（Claude Code、Codex、Cursor、Muse 等）读到这份文件后，请按下面的规则使用本仓库的 GitHub Actions 免费运行器。

## 可用机器（GitHub Actions 标准托管运行器，公开仓库免费不限量）

- `ubuntu-latest`：Linux，4 核 / 16GB 内存
- `windows-latest`：Windows，4 核 / 16GB 内存
- `macos-latest`：macOS M1（arm64），3 核 / 7GB 内存

仓库里已有 `.github/workflows/free-runners.yml`，是三系统冒烟测试（手动触发，打印各机器配置并上传 info 产物），三台机器均已验证可用。

## 什么时候用

遇到打包、跨平台构建、跑测试、批量处理文件、跑耗时脚本等任务，优先派到本仓库的 Actions 上跑，不要占用仓库主人的本地电脑。需要 Windows 或 Mac 环境、而本地没有时，尤其应该用这里。

## 怎么用

1. 在 `.github/workflows/` 下为每个任务新建独立的 workflow 文件（如 `build-app.yml`、`process-video.yml`），不要多个任务共用或互相覆盖同一个文件；触发方式用 `workflow_dispatch`，除非任务本身需要定时（`schedule`）或提交触发（`push`）。
2. 需要三系统时用 matrix 并行跑 `ubuntu-latest`、`windows-latest`、`macos-latest`。
3. 产物用 `actions/upload-artifact` 上传，命名清楚（如 `info-<os>`）。
4. 提交后触发运行：`gh workflow run <workflow文件> --repo yangzilong0725/open0725`，用 `gh run watch` 等结果；失败先看 `gh run view --log-failed` 排查，修好后重跑，不要盲目重试。
5. 跑完把运行链接和产物下载链接报告给仓库主人。

## 硬性规则

- 本仓库是**公开**的，代码和运行日志人人可见。密钥、token、证书只能放 GitHub Secrets，绝不能写进代码、workflow 或日志；私密代码和个人资料不要提交进来。
- 单次任务最长 6 小时，机器跑完即销毁，没有持久硬盘。结果必须在任务内上传为产物或提交回仓库，当场取回。
- macOS 机器可能排队较久，偶尔会因容量拿不到机器而失败；这种情况重跑失败的 job 即可。
- 不要把 Actions 用于挖矿、刷量、长期挂机跑无关服务等违反 GitHub 条款的用途，会导致账号被封。
- 不要修改仓库可见性，不要添加付款方式，不要删除已有 workflow，除非仓库主人明确要求。
