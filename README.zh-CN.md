# 英文采访原声与中文配音混音：一分钟 MVP

## 湃生万物单位后台配音

网站在全部中文段落经人工批准后，可以选择“湃生万物 company voice”。服务端先查询当前账号可用音色，再提交中文终稿，按任务 ID 查询到 `taskStatus=1`，下载 `voiceUrl`，转为 MP3，并调用 `recordDownload`。试听或下载前仍须确认披露 AI 配音。密钥只保存在服务端。

认证按[开发文档](https://www.pai-tech.net/docCenter.html?docCode=developmentMD)获取并缓存 `accessToken`，业务请求头使用 `appId` 和 `authorization`。须在派生万物后台“密钥管理”取得**文字转语音服务**的三项密钥，并向技术人员确认文字转语音业务接口的实际服务根地址（开发文档只指定了取令牌地址，文字转语音 Word 文档只给出相对路径）：

```sh
export PAISHENG_API_BASE='https://实际服务根地址'
export PAISHENG_APP_ID='该服务的 appId'
export PAISHENG_ACCESS_KEY='该服务的 accessKey'
export PAISHENG_ACCESS_SECRET='该服务的 accessSecret'
```

`PAISHENG_API_BASE` 应是拼接 `/txtConvertVoice` 前的地址；若部署另有服务前缀，须一并包含。令牌接口固定为 `https://api.pai-tech.net/manage/user/oauth2/access_token`，服务端会在过期前刷新，业务返回 `1001` 时重取一次。服务端还需安装 `ffmpeg` 以将后台返回的 WAV 或其他音频转成 MP3。可以设置 `PAISHENG_VOICE_TYPE` 指定默认音色；网页会从账号可用音色列表选择，不能提交无权限的音色。真实调用前，须确认账号可访问 `getVoiceTypeInfo`、`submit`、`resultQuery`、`recordDownload`，并且 `voiceUrl` 可由服务器下载。当前网页仍是短音频审校原型，每次配音最多 5,000 字；60 分钟项目应分为多次审校与导出，再在音频编辑器中拼接。

给技术人员的初步用量口径：最终发布中文配音总时长不超过 60 分钟。以每分钟约 250–300 个汉字估计，终稿约 1.5–1.8 万字；若预留一倍重生成与修改空间，请按最多约 120 分钟生成音频、3–3.6 万字做试用额度规划。当前网页按约一分钟短片段制作，因此可申请最多约 120 次合成提交的测试上限，单用户串行调用；如果后续验证了更长片段，可减少提交次数。每次请求低于 5,000 字。实际计费应以后台的字符数、生成时长、提交次数或套餐规则为准；查询状态的轮询次数另计，需请技术人员确认。英文录音转写和中文翻译不属于这一步的 TTS 用量。

这是一个为国际新闻编辑设计的最小可行版本：英文音频经过转写和中文初译后，程序会强制暂停，等待记者逐段核对，再生成中文配音。

项目介绍页位于 [`docs/index.html`](docs/index.html)，审校工作台位于 [`docs/app.html`](docs/app.html)。GitHub 仓库的 **Settings → Pages → Build and deployment** 已设为 **Deploy from a branch**，来源是 `main` 分支的 `/docs` 文件夹。工作台需要运行根目录的 FastAPI 服务；仅用 GitHub Pages 发布 `docs/` 时，上传和合成接口不会运行。公开仓库不包含本地课程记录、研究资料、采访或演示音频，以及 `runs/` 中的审校与生成结果。下面的 `trump_victory_speech_65s.mp3` 路径是本地演示样本；从公开仓库克隆后，请换成自己有权使用的音频文件。

## 网页工作台（邀请试用）

网页和 API 由同一个 FastAPI 应用提供。工作台可通过试用码直接打开本机 `input/audio/trump_victory_speech_65s.mp3` 和已有审校草稿，无须消耗转写与翻译额度；该样本仅供本地开发，不应作为公开演示素材。上传新音频时，可编辑本次术语表。工作台按数字、术语、事实提示和引语标记优先核查段落，可筛选、保存审校并导出 `human_edit_log.csv`。只有服务端保存了全部段落的批准状态、且制作人确认发布时披露 AI 声音，才会接受配音请求。

审校会话和修改记录保存在数据库中，有效期为七天；本地使用 SQLite，免费托管版使用 Neon PostgreSQL。刷新页面后输入试用码即可继续。审校区有置顶进度条和跳转到下一条待审风险段落的按钮。英文转写在翻译请求中被标为不可信数据，提示模型只把它作为待译文本；服务端密钥只用于请求头，不进入翻译提示词。原始录音在处理请求结束后删除；生成混音时，浏览器再次提交同一录音，服务端按 SHA-256 指纹核对，生成后删除。数据库只保存指纹，不保存录音或成品。付费转写/翻译和配音调用分别有每日额度，默认每天 20 次和 10 次。当前仍使用团队共用试用码，没有个人账号和逐人审校归属。

本地启动：

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
export DEMO_ACCESS_CODE='自己设置的一串长随机试用码'
# 推荐：Groq 负责英文转写和中文初译，edge-tts 免费生成中文 MP3
export AI_PROVIDER='groq'
export GROQ_API_KEY='有效的 Groq API Key'
# 默认配音无需 MINIMAX_API_KEY；可选填付费配音服务密钥
export MAX_PREPARES_PER_DAY=20
export MAX_SYNTHESIS_PER_DAY=10
.venv/bin/uvicorn app:app --host 127.0.0.1 --port 8000
```

然后打开 `http://127.0.0.1:8000/app.html`，输入试用码并点击“打开本地演示样本”。只体验审校时不需要 AI 服务密钥。配置 `AI_PROVIDER=groq` 与 `GROQ_API_KEY` 后，真实上传默认用 Whisper Large v3 生成带时间戳的英文转写，再由 Qwen3.8 27B 生成结构化中文初译。Groq 免费层有调用限制，能否使用以账户实际权限为准。可用 `GROQ_TRANSCRIPTION_MODEL` 和 `GROQ_TRANSLATION_MODEL` 调整模型。审校通过后，默认用 `edge-tts` 的 `zh-CN-YunxiNeural` 免费生成并下载中文 MP3；也可填 `zh-CN-XiaoxiaoNeural`。此方式无需 `MINIMAX_API_KEY`，但依赖微软在线语音服务及非官方库，服务不可用时网页会改为浏览器试听且不生成 MP3。`DEMO_ACCESS_CODE` 是团队共用访问限制，不能代替正式的个人账号认证。API Key 只放在服务端环境变量，不要提交到 GitHub，也不要填进网页。

受控试用版可使用仓库根目录的 `render.yaml` 部署到 **Render 免费 Web Service**。先在 Neon 创建免费 PostgreSQL 项目，再将其连接字符串作为 `DATABASE_URL` 填入 Render；同时填写自己设置的长随机 `DEMO_ACCESS_CODE`。没有数据库连接时服务会拒绝启动，避免免费实例休眠后丢失审校记录和每日额度。在 Render 的 Environment 页面设置 `AI_PROVIDER=groq` 并添加 `GROQ_API_KEY`；这样即使旧的 OpenRouter Key 仍在，服务也不会回退到它。默认免费配音不需要另填密钥。没有可用 Groq 额度时仍可使用课堂演示，但真实上传无法完成处理。Render 免费服务闲置后会休眠，首次访问可能较慢；免费额度有限，AI 服务调用可能产生费用。不要把数据库连接字符串、试用码或 API Key 提交到 GitHub。网页通过同域 `/api/prepare` 与 `/api/synthesize-mix` 调用后端。应用本身不限制上传文件大小；Groq、Render 等服务可能有自己的文件大小、时长和资源限制，较长录音的完整处理流程仍需验证。录音会传给配置的第三方服务。采访敏感内容应先取得编辑部批准和受访者相关授权，再邀请他人试用。

## 工作流

```text
英文音频
  -> 带时间戳的英文转写
  -> 新闻级中文初译
  -> review.csv（强制人工审校）
  -> 中文 AI 配音
  -> 首句英文原声 + 压低的英文原声与中文配音混音
```

网页目前只处理单一说话人的约一分钟音频。生成的 MP3 先保留首个带时间戳的英文句段，再把其余英文压低约 17 dB，叠加人工批准的中文配音。中文配音比原声长时，原声结束后中文会继续独立播放；当前尚未逐句拉伸或对齐。网页要求制作人在发布时披露 AI 配音；混音文件从英文原声开始，因此不会在开头插入口播披露。多人分轨和经授权的声音定制仍需后续实现。

## 1. 生成转写、初译和审校表

确保环境中已经配置 `OPENAI_API_KEY`，然后运行：

```bash
python3 pipeline.py prepare \
  --input input/audio/trump_victory_speech_65s.mp3 \
  --work-dir runs/trump_demo
```

程序会生成：

- `transcript.json`：英文全文、时间戳和原始转写信息。
- `translation_draft.json`：结构化中文初译。
- `review.csv`：给编辑逐段审校的表格。
- `audit.jsonl`：不包含 API Key 的处理记录。

## 2. 人工审校

用 Excel、Numbers 或任意表格软件打开 `runs/trump_demo/review.csv`：

1. 对照音频检查 `english_transcript`；如有错误，把正确原文写入 `editor_english_transcript`。
2. 检查人名、机构、数字、日期和政治口号。
3. 在 `editor_translation_zh` 写入最终中文；如果 AI 初译无需修改，也应复制过去，留下明确的人工确认痕迹。
4. 在 `editor_notes` 记录事实核查或改动原因。
5. 确认无误后，将该行 `review_status` 改为 `approved`。

检查进度：

```bash
python3 pipeline.py status --review runs/trump_demo/review.csv
```

## 3. 选择高质量中文声音

已经接入两套云端 TTS；原来的 macOS 系统声音只保留为离线兜底：

| 后端 | 适合场景 | 当前默认模型 | 注意事项 |
|---|---|---|---|
| MiniMax | 中文新闻、解说、播客；优先推荐 | `speech-2.8-hd` | 中文控制直接，默认使用平台预置音色，不克隆真人 |
| ElevenLabs | 更强的情绪表现、跨语种项目 | `eleven_v4` | 先在 Voice Library 试听中文，再把 `voice_id` 配进环境变量 |
| Google Chirp 3 HD | 已经使用 Google Cloud、重视企业部署 | 尚未接入 | 普通话可用，价格清晰，后续可作为第三后端 |
| Azure Speech | 机构已有 Azure、需要正式的个人声音同意流程 | 尚未接入 | Personal Voice 要求说话人录制同意声明 |

### 推荐：MiniMax

在 MiniMax 开放平台创建 API Key，然后只在当前终端设置环境变量，不要把密钥写进项目文件：

```bash
export MINIMAX_API_KEY='你的密钥'

python3 pipeline.py synthesize-minimax \
  --review runs/trump_demo_local/review.csv \
  --output runs/trump_demo_local/trump_zh_minimax.mp3
```

默认参数是 `speech-2.8-hd`、预置音色 `male-qn-qingse` 和 `0.96` 倍语速。试听后可替换平台提供的其他音色：

```bash
python3 pipeline.py synthesize-minimax \
  --review runs/trump_demo_local/review.csv \
  --output runs/trump_demo_local/trump_zh_minimax.mp3 \
  --voice '你的 MiniMax voice_id' \
  --speed 0.94
```

### 备选：ElevenLabs

先在 ElevenLabs Voice Library 选择一款普通话试听自然的预置声音，复制它的 Voice ID：

```bash
export ELEVENLABS_API_KEY='你的密钥'
export ELEVENLABS_VOICE_ID='你选中的 voice_id'

python3 pipeline.py synthesize-elevenlabs \
  --review runs/trump_demo_local/review.csv \
  --output runs/trump_demo_local/trump_zh_elevenlabs.mp3
```

也可以用 `--voice-id` 和 `--tts-model` 临时覆盖。默认模型是 `eleven_v4`，中文语言码固定为 `zh`。

## 4. 生成正式中文配音

只有全部分段都标记为 `approved` 后，下面的命令才会运行：

```bash
python3 pipeline.py synthesize-minimax \
  --review runs/trump_demo/review.csv \
  --output runs/trump_demo/trump_zh_approved.mp3
```

为了展示技术链路，可以显式加上 `--allow-unreviewed-demo`。这样得到的文件必须标为“未经人工审校的演示稿”，不得直接发布。

这个开关同样适用于 MiniMax 和 ElevenLabs。例如当前特朗普样本尚未完成人工审校，只能这样生成内部试听：

```bash
python3 pipeline.py synthesize-minimax \
  --review runs/trump_demo_local/review.csv \
  --output runs/trump_demo_local/trump_zh_minimax_unreviewed.mp3 \
  --allow-unreviewed-demo
```

如果暂时没有任何云端 API Key，可把本地转写和翻译草稿导入同一套审校流程，并使用 macOS 的通用普通话声音生成技术演示稿。该声音自然度较低，不建议发布：

```bash
python3 pipeline.py import-draft \
  --transcript runs/trump_demo_local/transcript_verified.json \
  --translation runs/trump_demo_local/translation_draft_local.json \
  --work-dir runs/trump_demo_local

python3 pipeline.py synthesize-local \
  --review runs/trump_demo_local/review.csv \
  --output runs/trump_demo_local/trump_zh_unreviewed_demo.mp3 \
  --allow-unreviewed-demo
```

## 新闻与合规边界

- 默认中文声音是通用 AI 声音，不模仿特朗普或其他真实人物。
- 声音克隆或定制必须取得说话人的明确授权，并保留同意记录。公开人物的公开视频不等于声音克隆授权。
- 对外发布时应清楚告知听众中文声音由 AI 生成。
- 匿名信源、未公开采访和其他敏感音频不应在未获编辑部批准时上传第三方服务；后续版本应提供本地转写和本地翻译选项。
- `review.csv` 是产品的核心，不是临时障碍：最终责任由新闻编辑承担。

## 成本与选型备注

价格会变动，上线前应再次查看厂商官方页面。2026 年 10 月查询时，MiniMax `speech-2.8-hd` 的标价为每百万字符 100 美元、Turbo 为 60 美元；ElevenLabs 的主流多语种/表现力模型页面显示约每千字符 0.10 美元；Google Chirp 3 HD 为每百万字符 30 美元。对一分钟中文稿，实际成本通常很低，选型应优先比较音色、专名发音、数据协议和编辑流程。

- MiniMax API 文档：https://platform.minimax.io/docs/api-reference/speech-t2a-http
- MiniMax 定价：https://platform.minimax.io/subscribe/token-plan?tab=api-enterprise
- ElevenLabs 模型：https://elevenlabs.io/docs/overview/models
- ElevenLabs API 定价：https://elevenlabs.io/pricing/api
- Google Chirp 3 HD：https://docs.cloud.google.com/text-to-speech/docs/chirp3-hd
- Google Cloud TTS 定价：https://cloud.google.com/text-to-speech/pricing
- Azure Personal Voice 同意流程：https://learn.microsoft.com/azure/ai-services/speech-service/personal-voice-create-consent

## 可替换模型

命令行参数可替换转写、翻译、TTS 模型和声音：

```bash
python3 pipeline.py prepare --help
python3 pipeline.py synthesize --help
```

当前默认配置：

- 转写：`whisper-1`，因为 V1 需要分段时间戳。
- 翻译：`gpt-5-mini`，使用严格 JSON Schema 输出。
- 原有配音后端：`gpt-4o-mini-tts`，通用声音 `cedar`。
- 推荐中文配音：MiniMax `speech-2.8-hd`，预置声音 `male-qn-qingse`。
- 高表现力备选：ElevenLabs `eleven_v4`，声音由编辑试听后指定。
