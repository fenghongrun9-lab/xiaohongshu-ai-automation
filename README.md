# 小红书AI自动化

用 AI 自动做小红书图文：找爆款 → 写文案 → 做图片 → 发帖，全程总调度指挥，做到“发出去”为止。

## 架构：总调度调用，不是层级传递

用户只跟总调度说话，总调度调用各个工人，工人之间不互相说话，做完都交回总调度。

- 总调度：Gemini 4 Hydrogen（gemini-4-hydrogen），听懂想法、写任务卡、指挥每一步
- 找爆款：先用 Tavily / DuckDuckGo 搜索，再用 Gemini 分析，给 3 个选题，总调度选 1 个
- 写文案：Gemini，写标题、正文、标签
- 做图片：Gemini 写提示词、决定画几张（一般 4-6 张，第一张是封面），即梦 Seedream 执行
- 发帖：social-auto-upload，改好各平台格式再发

任务卡 task.md 会记录用户原话和平台要求（比如只发小红书），每个工人开始前先读卡。

## 范围 v1

- 只做图片，不做视频，不看评论
- 只发小红书、抖音、快手图文（B站、视频号目前只能发视频，暂不支持图文）

## 模型与工具

- Gemini：gemini-4-hydrogen，免费层每天约 20 次请求
- 即梦：火山方舟 Ark，doubao-seedream-4-0-260415，比例 3:4，1080x1440
- 搜索：Tavily（免费每月 1000 次）
- 下载 / 转文字：yt-dlp、faster-whisper（本地）
- 发帖：social-auto-upload

## 配置

所有 Key 从 .env 读，不要写死在代码里：
GEMINI_API_KEY、ARK_API_KEY、TAVILY_API_KEY

先跑 dry-run，不真正发帖，成品放在 output/ 文件夹。
