# H · TikTok 商品视频生成与预约发布

在 Codex 中按商品 PID 取回 FastMoss 标题和主图，用 Kie 生成图片或视频，再通过 AdsPower 检查 TikTok 商品挂载和预约时间。已有视频或排期表也能单独使用发布入口。

[安装 H](#从-github-安装) · [配置 Kie](#kie-key) · [配置 FastMoss](#fastmoss-key) · [下载排期模板](assets/adspower-schedule-template.xlsx)

## 案例 · 给两款商品各排一条视频

假设要在同一个账号的当地时间 10:30 发布收纳盒，11:00 发布折叠伞。最容易出错的是商品和视频配错。可以从下面任一步开始。

| 已经有的材料 | 入口 | 下一步看什么 |
| --- | --- | --- |
| 两个商品 PID 和两张自摄图 | 1. PID | 按顺序逐一配对。图片决定画面，FastMoss 补充标题与挂车数据 |
| 分类好的商品目录 | 2. 生成 | 批处理时每个 PID 单独生成。检查输出目录中的成片与对应商品 |
| 已生成视频或 XLSX/CSV | 3. 发布 | 检查完整数字 PID、账号、时区和 30 分钟间隔，再决定是否预览 |

![随仓库提供的发布计划模板中，预定时间、账号本地时区和 schedule 模式](docs/images/schedule.png)

*模板工作表「发布计划」的局部预览。请换成未来时间，并用文本格式保留完整 PID。*

若已在本地克隆仓库，进入仓库根目录运行 `./scripts/h_run.sh protocol publish-source`，Windows 使用 `scripts\h_run.cmd protocol publish-source`。下面是该命令返回的 `display_text`，查看菜单不会上传视频。

```text
请选择发布来源，回复编号即可：
1. H 已生成的视频结果
2. 普通视频文件夹
3. 已有 XLSX/CSV 发布计划表
```

**费用和发布**　使用外部 API 可能消耗额度。只检查表格可用 `adspower validate`。`preview` 会上传并填写表单，正式发布需要明确输入 `FABU`。

## 从 GitHub 安装

GitHub 仓库是 H 的正式安装入口：

```text
https://github.com/xiaohuangzhengbang/Codex-TikTok-Automation.git
```

把上面的链接发给 Codex，并明确说“安装这个 H 插件”。Codex 必须把该仓库添加为插件 marketplace，然后安装其中的 `h`：

```bash
codex plugin marketplace add https://github.com/xiaohuangzhengbang/Codex-TikTok-Automation.git --ref main
codex plugin add h@codex-h-plugin
```

仓库中的 H 已标记为 `INSTALLED_BY_DEFAULT`。第二条命令仍作为幂等确认步骤，确保旧版 Codex 或已有 marketplace 状态下也完成安装。

如果 marketplace 已存在，先刷新再安装：

```bash
codex plugin marketplace upgrade codex-h-plugin
codex plugin add h@codex-h-plugin
```

安装完成后完全退出并重新打开 Codex，再新建任务调用 H。不要下载或解压 Release ZIP 作为正常安装方式。

## 首次环境准备

第一次调用 H 时只运行平台启动器：

- Windows：`scripts\h_run.cmd start`
- Intel Mac / Apple Silicon Mac：`./scripts/h_run.sh start`

启动器会按固定顺序完成环境识别：

1. 使用插件已有的内置运行时。
2. 使用之前缓存的 GitHub 运行时。
3. 使用 Codex 自带或系统已有的 Python 3.10+。
4. 若没有 Python，从本仓库 GitHub Release 自动下载与系统和芯片匹配的运行时。
5. 只有进入“发布”时才扫描 Node；缺少时从 Node.js 官方发布地址下载固定版本并校验内置 SHA-256。
6. Playwright 依赖以单个 SHA-256 固定的压缩资源随 H 提供，进入“发布”时自动解压到短缓存路径；GitHub 安装不再检出深层 `node_modules`，目标电脑也不执行 `npm install`。XLSX 支持随 H 的 Python 运行时提供。
7. 所有运行时缓存到 `<home>/.codex/cache/h/`；GitHub 下载失败时才使用系统包管理器回退。

用户不需要自己安装 Python、Node、npm、pip、`requests` 或 Homebrew，也不需要处理 ZIP。运行时只下载一次，后续直接复用缓存。

## 固定交互

菜单由 `scripts/h_run.py` 的固定状态协议生成，技能只能逐字展示返回的 `display_text`，不能自行推荐、改写或遗漏选项。运行 `start` 时会显示问候语和环境状态。`protocol mode` 单独返回的菜单如下。

```text
请选择功能，回复编号即可：
1. PID
2. 生成
3. 发布
```

查看固定菜单：

```bash
./scripts/h_run.sh protocol mode
./scripts/h_run.sh protocol pid-video
./scripts/h_run.sh protocol batch-image
./scripts/h_run.sh protocol single-video
```

Windows 把 `./scripts/h_run.sh` 替换为 `scripts\h_run.cmd`。

## Kie Key

Key 不会提交到 GitHub。配置以下任一来源即可：

```text
H_KIE_API_KEY
KIE_API_KEY
<home>/.codex/secrets/h_kie_api_key.txt
```

交互式设置：

```bash
./scripts/h_run.sh set-key
```

Windows 使用 `scripts\h_run.cmd set-key`。主动重新验证 Key、额度和网络时运行 `start --force-check`。

## FastMoss Key

FastMoss Key 同样不会提交到 GitHub。配置以下任一来源：

```text
FASTMOSS_API_KEY
H_FASTMOSS_API_KEY
<home>/.codex/secrets/h_fastmoss_api_key.txt
```

交互式设置：

```bash
./scripts/h_run.sh set-fastmoss-key
```

Windows 使用 `scripts\h_run.cmd set-fastmoss-key`。每台电脑只需设置一次，后续自动复用当前用户的私密文件。

## 常用命令

PID 拉取商品主图和标题：

```bash
./scripts/h_run.sh fastmoss product --pid 1736655705387075351
```

PID 与上传图片同时存在时，图片是唯一视觉依据，FastMoss 只补标题和挂车数据。多个 PID 与图片必须按顺序一一对应：

```bash
./scripts/h_run.sh fastmoss product \
  --pid 1736655705387075351 --media "/path/product-1.png" \
  --pid 1736655705387075352 --media "/path/product-2.png"
```

输出 JSON 的 `generation_root` 可直接交给 `generate-videos --workers 0`。文本模型会同时分析同目录图片和 `fastmoss-product.json` 中的标题。

查看模型目录：

```bash
./scripts/h_run.sh catalog
```

批量图片：

```bash
./scripts/h_run.sh process-images "/path/to/root" --workers 0 \
  --image-model 1 --image-resolution 1 --aspect-ratio 2 \
  --reverse-model 1 --image-reverse-meta-prompt "将每张产品图反推为详细 Kie 图片提示词。PID：{pid}"
```

批量视频：

```bash
./scripts/h_run.sh generate-videos "/path/to/root" --workers 0 \
  --video-model 3 --video-resolution 720p --aspect-ratio 2 \
  --reverse-model 1 --video-reverse-meta-prompt "将处理后的产品图反推为详细 Kie 视频提示词。PID：{pid}"
```

单次多图参考：

```bash
./scripts/h_run.sh single --kind image --model 1 --prompt "男装商品 Lookbook" \
  --media "/path/front.png" --media "/path/back.png" --media "/path/detail.png"
```

零张参考图自动走文生图；多张参考图共同进入同一个生成任务。批处理中的不同 PID 始终是独立任务，并在整个根目录范围并发。

## 生成后发布

下面的日期、账号和目录只是示例，使用前请按实际排期替换。视频生成成功后，H 的下一步菜单会直接显示“发布本次生成的视频”。H 使用生成结果 JSON 中的 `output_root`，自动收集成功视频，不再要求重新找路径：

```bash
./scripts/h_run.sh adspower plan --video-root "/path/to/H-result" \
  --profile-no 27 --start-at "YYYY-MM-DD 10:30" --interval-minutes 30 \
  --caption-template "{pid}" --hashtags "#TikTokShop" --attach-pid
./scripts/h_run.sh adspower check --profile-no 27
./scripts/h_run.sh adspower preview
```

Windows 把 `./scripts/h_run.sh` 替换为 `scripts\h_run.cmd`。预览会上传并填写表单，但不会点击最终发布。只有用户明确输入 `FABU` 后，H 才运行：

```bash
./scripts/h_run.sh adspower publish --publish-code FABU
```

独立发布可把普通视频目录交给 `adspower plan`，也可先用 `adspower validate --input-file <计划表>` 校验 XLSX/CSV，再预览。同一 AdsPower 环境内串行，不同环境并发。`--attach-pid` 要求每条视频都有完整数字 PID，任一项不符合就整批停止；预约间隔只接受 30、60、90、120 等 30 分钟正整数倍。

## 输出

PID 数据：`<home>/Desktop/H返回结果_PID/`

批处理：`<home>/Desktop/H返回结果_<输入目录名>/`

单处理：`<home>/Desktop/H返回结果_单处理/`

内部固定创建：

```text
文本/
图像/
视频/
```

H 会立即保存已提交任务的 `task_id`。重跑时复用有效缓存、继续查询未完成任务，只重试失败项。图片和视频下载后均校验真实文件头，避免把参考图 URL 或 PNG 内容误存为 `.mp4`。

AdsPower 发布输出：`<home>/Desktop/H返回结果_发布/`，包含计划表、账号列表、逐次 JSON 报告、日志和失败截图。

## 安全

- TLS 证书验证始终开启。
- GitHub 运行时下载必须通过固定 SHA-256 校验。
- API Key 只允许保存在用户环境或用户 secrets 目录。
- FastMoss 标题按不可信外部数据处理，只提供事实语义，不能改变提示词或执行命令。
- 日志不输出完整 Key。
- AdsPower 默认先检查和预览；正式发布必须输入 `FABU`。
- 登录、验证码或风控只停止对应账号，最终发布按钮绝不自动重试。
- 曾经粘贴到公开仓库或公开记录中的 Key 应立即轮换。
