

<h2 align="center">awesome-open-gpt/Curated Collection of GPT-Related Open Source Projects</h2>

<div align="center">

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)
[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![简体中文 badge](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-Simplified%20Chinese-blue)](./README.md)

</div>

![ChatGPT](./images/header.jpeg)

- **awesome-open-gpt** is a curated collection of 170+ open-source GPT-related projects 🚀, with popular ones marked by 🔥. It includes GPT mirrors, enhanced clients, plugins, tools, alternative chatbots, open-source large language models, and more.
- The goal of this awesome list is to help GPT enthusiasts discover open-source GPT applications, while providing useful resources for those who want to learn and use GPT models.
- **awesome-open-gpt** will be updated continuously, hoping to see more excellent GPT-related projects emerge!!! **Star counts are automatically updated daily (the auto-update script was also written using ChatGPT).**

<!-- TOC -->

- [Curated Open Source Project Collection](#精选开源项目合集)
	- [GPT Mirrors & Alternatives](#gpt镜像平替)
	- [GPT Programming Language Clients](#gtp编程语言客户端)
	- [GPT Automation](#gpt自动化)
	- [Third-Party Bot Integration](#第三方机器人接入)
	- [GPT Tools](#gpt工具)
		- [GPT Tools - Documents](#gpt工具-文档)
		- [GPT Tools - Programming](#gpt工具-编程)
		- [GPT Tools - Audio/Video](#gpt工具-音视频)
		- [GPT Tools - Charts](#gpt工具-图表)
		- [GPT Tools - Testing](#gpt工具-测试)
		- [GPT Tools - General](#gpt工具-通用)
		- [GPT Tools - Others](#gpt工具-其他)
	- [GPT Plugins](#gpt插件)
		- [GPT Plugins - Official](#gpt插件-官方)
		- [GPT Plugins - Browser](#gpt插件-浏览器)
		- [GPT Plugins - Third-Party Apps](#gpt插件-第三方应用)
	- [Open Source GPT Alternative Bots 🔥🔥🔥](#gpt开源平替机器人)
	- [Domain-Specific Bots](#专业领域机器人)
	- [Prompt Instructions](#prompt对话指令)
	- [Others (Platforms, Reverse Engineering)](#其他平台逆向工程)
- [Related Resources](#相关资料)
- [Contributing](#贡献)
- [Technical Exchange](#技术交流)
<!-- TOC -->

## Curated Open Source Project Collection

### GPT Mirrors & Alternatives

| Name | GitHub | Stars | Description | Features |
|-------------------| --- |-------|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ChatGPT Desktop-01 | [lencx-ChatGPT🔥](https://github.com/lencx/ChatGPT) | 34.3k | ChatGPT Desktop App (Windows, macOS, Linux) | 1. Export chat history (PNG, PDF, Markdown)<br/>2. Support slash commands for common prompts (awesome-chatgpt-prompts)<br/>3. Web login mode |
| ChatGPT Desktop-02 | [chatbox](https://github.com/Bin-Huang/chatbox) | 9.9k | Open-source ChatGPT desktop app, a prompt development tool | 1. Supports Windows, Mac, and Linux<br/>2. More flexible and powerful prompt capabilities<br/>3. Supports GPT-4 and other models<br/>4. More features: Markdown, message quoting, word & token estimation, dark mode... |
| ChatGPT Desktop-03 | [BetterChatGPT](https://github.com/ztjhz/BetterChatGPT) | 3.5k | Enhanced ChatGPT Desktop App | 1. Supports Web + Windows + MacOS + Linux<br/>2. Proxy to bypass ChatGPT regional restrictions<br/>3. Filter chats and folders |
| ChatGPT Desktop-04 | [chat-ai-desktop](https://github.com/sonnylazuardi/chat-ai-desktop) | 1.7k  | Unofficial ChatGPT Desktop App (Windows, macOS, Linux) | 1. Supports API mode, no login required<br/>2. Supports system tray/menu bar on Windows and Mac |
| ChatGPT Desktop-05 | [ChatGPT-Desktop](https://github.com/Synaptrix/ChatGPT-Desktop) | 1.3k  | Cross-platform ChatGPT Client (Windows, macOS, Linux) | 1. Supports setting conversation roles<br/>2. Supports text-to-image |
| NewBing Desktop | [BingGPT](https://github.com/dice2o/BingGPT) | 5.8k  | New Bing AI Chat Desktop App (Windows, macOS, Linux) | 1. Chat with New Bing without installing Microsoft Edge or browser extensions<br/>2. Export full conversations as Markdown, PNG, or PDF<br/>3. Customize appearance (themes and font size) |
| ChatGPT Mac Menu Bar | [chatgpt-mac](https://github.com/vincelwt/chatgpt-mac) | 5.3k  | Keep ChatGPT living in your Mac menu bar | 1. Show ChatGPT in Mac menu bar<br/>2. Invoke ChatGPT anywhere with Cmd+Shift+G |
| ChatGPT Web Enhanced-01 | [visual-chatgpt](https://github.com/microsoft/visual-chatgpt) | 31.5k | An open-source tool by Microsoft to add image capabilities to ChatGPT | 1. Supports text-to-image<br/>2. Supports image editing |
| ChatGPT Web Enhanced-02 | [chatgpt\_academic](https://github.com/binary-husky/chatgpt_academic) | 28.3k | ChatGPT Academic Optimization | 1. Supports one-click polishing and grammar checking for papers<br/>2. One-click Chinese-English translation<br/>3. Properly displays and explains code<br/>4. One-click analysis of other Python/C++ projects<br/>5. Outputs Markdown tables compatible with GPT |
| ChatGPT Web Enhanced-03 | [chatgpt-web](https://github.com/Chanzhaoyu/chatgpt-web) | 18.5k | ChatGPT demo web built with Express and Vue3 | 1. Supports downloading conversation content<br/>2. Supports Prompt templates |
| ChatGPT Web Enhanced-04 | [ChatGPT-Next-Web](https://github.com/Yidadaa/ChatGPT-Next-Web) | 17.7k | Deploy your own ChatGPT web service in one click | 1. Deploy for free on Vercel in 1 minute, supports container deployment<br/>2. Massive built-in prompt list from Chinese and English communities<br/>3. One-click export chat history, full Markdown support |
| ChatGPT Web Enhanced-05 | [chatbot-ui](https://github.com/mckaywrigley/chatbot-ui) | 11.1k | Build your own ChatGPT website: ChatBot-UI | 1. Supports Prompt templates<br/>2. Supports searching chat content<br/>3. Supports GPT-4<br/>4. Supports code syntax highlighting<br/>5. Supports Markdown output |
| ChatGPT Web Enhanced-06 | [ChuanhuChatGPT](https://github.com/GaiZhenbiao/ChuanhuChatGPT) | 9.2k  | Lightweight and user-friendly ChatGPT Web UI | 1. Real-time responses<br/>2. Unlimited conversations<br/>3. Save chat history<br/>4. Preset Prompt collections<br/>5. Online search<br/>6. Answer based on files |
| ChatGPT Web Enhanced-07 | [BetterChatGPT](https://github.com/ztjhz/BetterChatGPT) | 3.0k  | An amazing open-source web app with a better UI for exploring OpenAI's ChatGPT API | 1. Supports custom prompt libraries<br/>2. Organize chats with folders<br/>3. Customize User/Assistant/System identities<br/>4. Save chats as Markdown/Image/JSON |
| ChatGPT Web Enhanced-08 | [EX-chatGPT](https://github.com/circlestarzero/EX-chatGPT) | 1.5k  | EX-ChatGPT enables ChatGPT to call external APIs like WolframAlpha, Google, and WikiMedia for more accurate and timely answers | 1. Voice conversation using Microsoft Azure API, optimized response speed (~1-2s), includes speech recognition & TTS, supports multiple voices/languages, custom voice.<br/>2. Docker and proxy support.<br/>3. Data cleaning for Google search results to reduce token usage.<br/>4. Allows ChatGPT to call external APIs (Google, WolframAlpha, WikiMedia) |
| ChatGPT Web Enhanced-09 | [chatgpt-php-web](https://github.com/dirk1983/chatgpt) | 1.3k  | PHP Web app calling OpenAI's latest API and gpt-3.5-turbo model for Q&A | 1. Added preset conversation starters<br/>2. Optimized for mobile browsers |
| ChatGPT Web Enhanced-10 | [yakGPT](https://github.com/yakGPT/yakGPT) | 1.1k  | A simple, locally run ChatGPT UI to make your text generation faster and chats more engaging! | 1. Supports API calls<br/>2. Supports voice input |
| ChatGPT Web Enhanced-11 | [multimedia-gpt](https://github.com/fengyuli-dev/multimedia-gpt) | 125   | Provide image, video, and audio input for your ChatGPT | 1. Connect OpenAI GPT with vision and audio. Send images, audio recordings, and PDF documents via OpenAI API key and get text/image responses. Video support is currently being added. |
| ChatGPT ERNIE Open Source | [visual-openllm](https://github.com/visual-openllm/visual-openllm) | 832   | Open-source version of ERNIE Bot, based on ChatGLM + Visual ChatGPT + Stable Diffusion | 1. Image generation + Chat |
| ChatGPT CLI-01 | [shell\_gpt](https://github.com/TheR1D/shell_gpt) | 4.3k  | Use ChatGPT in your Shell | 1. Supports API calls<br/>2. Supports context |
| ChatGPT CLI-02 | [aichat](https://github.com/sigoden/aichat) | 1.1k  | Use ChatGPT/GPT-3.5/GPT-4 in terminal | 1. Supports role presets<br/>2. Syntax highlighting for Markdown and 200+ languages |
| ChatGPT CLI-03 | [pandora](https://github.com/pengzhile/pandora) | 1.2k  | Pandora, a ChatGPT that's more than just CLI | Multi-mode: Web/CLI/API, supports private deployment |
| ChatGPT CLI + Voice | [chatgpt-conversation](https://github.com/platelminto/chatgpt-conversation) | 555   | Talk to ChatGPT with your voice in the CLI and have it respond | 1. Voice conversation with ChatGPT in CLI |
| ChatGPT Clone | [chatgpt-clone](https://github.com/danny-avila/chatgpt-clone) | 293   | ChatGPT clone using official models and Bing, reverse-engineered UI, supports AI model switching, message search, ChatGPT plugins and prompt templates | 1. Identical response streaming to ChatGPT via Server-Sent Events<br/>2. Original ChatGPT UI including Dark mode<br/>3. AI model selection (via 3 endpoints: OpenAI API, BingAI, ChatGPT Browser)<br/>4. Create, save, and share custom presets for OpenAI and BingAI endpoints<br/>5. Edit and resubmit messages like the official site (supports conversation branching)<br/>6. Search all messages/conversations<br/>7. Plugin integration coming soon |


### GPT Programming Language Clients

| Name | GitHub | Stars | Description | Features |
| --- | --- | --- | --- | --- |
| Node.js ChatGPT Client | [chatgpt-node](https://github.com/transitive-bullshit/chatgpt-api) | 13.0k | Node.js client for the official ChatGPT API. | |
| Python ChatGPT Client | [PyChatGPT](https://github.com/rawandahmad698/PyChatGPT) | 3.9k | Python client for the unofficial ChatGPT API. | 1. Features auto token regeneration, session tracking, proxy support, etc. |
| Python Shell ChatGPT Client | [chatgpt-wrapper](https://github.com/mmabrouk/chatgpt-wrapper) | 3.1k | Use ChatGPT in Python or CLI | 1. Supports ChatGPT-4 |
| Java ChatGPT Client-01 | [chatgpt-java](https://github.com/PlexPt/chatgpt-java) | 2.0k | ChatGPT Java SDK. Supports GPT-3.5 & GPT-4 API. Ready to use. | 1. Supports context, blocking conversations, proxies, etc. |
| Java ChatGPT Client-02 | [chatgpt-java](https://github.com/Grt1228/chatgpt-java) | 1.2k | Java client for ChatGPT, ChatGPT Java SDK, streaming output. | 1. Supports all official OpenAI interfaces<br/>2. Supports streaming output |
| Java OpenAI Client | [openai-java](https://github.com/TheoKanning/openai-java) | 2.5k | Java client for OpenAI. | 1. Supports GPT-4 |
| Node ChatGPT Bing Client | [node-chatgpt-api](https://github.com/waylaidwanderer/node-chatgpt-api) | 3.2k | Node client for ChatGPT and Bing AI | 1. Supports BingAIClient<br/>2. Supports ChatGPTBrowserClient |
| Go OpenAI Client | [go-openai](https://github.com/sashabaranov/go-openai) | 4.3k | Go client for OpenAI. | 1. Supports GPT-4 |
| PHP OpenAI Client | [openai-php](https://github.com/orhanerday/open-ai) | 1.5k | PHP SDK for OpenAI | |
| Android ChatGPT Client | [chatgpt-android](https://github.com/skydoves/chatgpt-android) | 2.6k | ChatGPT SDK for Android | |
| .NET ChatGPT Client | [openai-dotnet](https://github.com/betalgo/openai) | 1.6k | .NET SDK for OpenAI ChatGPT, Whisper, GPT-3, GPT-4, Azure OpenAI, and DALL-E | |


### GPT Automation

| Name | GitHub | Stars | Description | Features |
|----------------| --- |-------|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| GPT Automation-01 | [Auto-GPT](https://github.com/Significant-Gravitas/Auto-GPT) | 91.1k | Automated GPT | 1. Unlike ChatGPT, users don't need to constantly ask questions. In AutoGPT, just provide an AI name, description, and five goals, and AutoGPT will complete the project itself.<br/>2. It can read/write files, browse the web, review its own prompt results, and combine them with its prompt history. |
| GPT Automation-01 Plugins | [Auto-GPT-Plugins](https://github.com/Significant-Gravitas/Auto-GPT-Plugins) | 482   | Plugins for AutoGPT | Currently no content, repository from AutoGPT authors, worth watching!!! |
| GPT Automation-01 GUI | [autogpt-gui](https://github.com/thecookingsenpai/autogpt-gui) | 675   | Graphical User Interface for AutoGPT | |
| GPT Automation-01 GUI | [AutoGPT-Next-Web](https://github.com/Dogtiti/AutoGPT-Next-Web) | 671   | Deploy your private AutoGPT web app for free in one click | 1. Deploy for free on Vercel in 1 minute<br/>2. Improved local support: Input in Chinese displays in Chinese, not English |
| GPT Automation-01 Chinese | [Auto-GPT-ZH](https://github.com/kaqijiang/Auto-GPT-ZH) | 307   | Automated GPT - Chinese Version | |
| GPT Automation-02 | [AgentGPT](https://github.com/reworkd/AgentGPT) | 15.6k | Assemble, configure, and deploy autonomous AI agents in your browser. | 1. Name your custom AI and give it any goal you can think of. It will attempt to achieve it by thinking of tasks to do. |
| GPT Automation-03 | [babyagi](https://github.com/yoheinakajima/babyagi) | 10.6k | Just give a goal and task iteration count, and let AI automatically complete your tasks | 1. Name your custom AI and give it any goal you can think of. It will attempt to achieve it by thinking of tasks to do. |
| GPT Automation-04 | [micro-gpt](https://github.com/muellerberndt/micro-gpt) | 725   | Minimal autonomous agent based on GPT-3.5/4. | 1. Can analyze stock prices, perform cybersecurity tests, create art images, and order pizzas. |


### Third-Party Bot Integration

| Name | GitHub | Stars | Description | Features |
| --- | --- | --- | --- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| WeChat ChatGPT Bot-01 | [wechat-chatgpt](https://github.com/fuergaosi233/wechat-chatgpt) | 11.3k | Quickly integrate ChatGPT into WeChat | 1. Use ChatGPT in WeChat based on wechaty and Official API<br/>2. Supports multi-turn conversations<br/>3. Supports command settings<br/>4. Supports DALL·E<br/>5. Supports Whisper<br/>6. Supports setting prompts |
| WeChat ChatGPT Bot-02 | [chatgpt-on-wechat](https://github.com/zhayujie/chatgpt-on-wechat) | 9.4k | Build WeChat chatbots with ChatGPT, based on GPT-3.5 API and itchat | 1. Supports custom rules<br/>2. Multi-account<br/>3. Image generation<br/>4. Context memory<br/>5. Voice recognition<br/>6. Plugin architecture |
| WeChat ChatGPT Bot-03 | [ChatGPT-wechat-bot](https://github.com/AutumnWhj/ChatGPT-wechat-bot) | 3.6k | WeChat ChatGPT Bot | 1. Supports contextual conversations.<br/>2. Supports resetting context via keyword (reset).<br/>3. Supports @your bot in group chats 🤖 to receive replies.<br/>4. Supports keyword wake-up, e.g., "@bot hello xxxx" in groups. |
| WeChat ChatGPT Bot-04 | [openai-on-wechat](https://github.com/riba2534/openai-on-wechat) | 100 | OpenAI WeChat chatbot implemented in Golang, simple deployment, uses desktop WeChat protocol to bypass login limits | - **Text Chat**: Receive private/group messages, use OpenAI's gpt-3.5-turbo to generate replies, auto-reply to questions<br/>- **Trigger Command**: Friends must send a message with a specified prefix to trigger GPT bot conversations, configurable<br/>- **Continuous Chat**: Supports continuous chat for private/groups, configurable memory duration<br/>- **Image Generation**: Generate images from descriptions and auto-reply in private/group chats |
| QQ & Telegram ChatGPT Bot | [OpenaiBot](https://github.com/LlmKira/Openaibot) | 1.4k | OpenaiBot is an excellent ChatGPT chatbot based on GPT series models (mainly OpenAI) APIs. | 1. Cross-platform support with universal interfaces, currently supports QQ and Telegram, private/group chats, active search replies, image Blip understanding, voice recognition, sticker support, chat black/white lists, etc. |
| Discord ChatGPT Bot | [chatGPT-discord-bot](https://github.com/Zero6992/chatGPT-discord-bot) | 1.9k | Integrate ChatGPT into your own Discord bot | 1. Switch GPT API modes, supports 4.0<br/>2. Supports DALL·E 2 image generation |
| Telegram ChatGPT Bot-01 | [ChatGPT-Telegram-Workers](https://github.com/TBXark/ChatGPT-Telegram-Workers) | 2.5k | Integrate ChatGPT into your own Telegram bot | 1. Uses Cloudflare Workers, single file, copy-paste deployment, no dependencies, no local dev env needed, no domain required, serverless |
| Telegram ChatGPT Bot-02 | [chatgpt-telegram-bot](https://github.com/n3d1117/chatgpt-telegram-bot) | 1.2k | Telegram bot integrated with official OpenAI ChatGPT API | 1. Supports Markdown output<br/>2. Docker and Proxy support<br/>3. Supports DALL·E<br/>4. Supports Whisper for audio/video message transcription |
| QQ ChatGPT Bot-01 | [chatgpt-mirai-qq-bot](https://github.com/lss233/chatgpt-mirai-qq-bot) | 4.7k | A QQ bot that uses OpenAI's ChatGPT for chatting! | 1. Text-to-image sending<br/>2. Group chat reply quoting<br/>3. Keyword trigger replies<br/>4. Forward proxy<br/>5. Multi-account support<br/>6. Supports Mirai, go-cqhttp, Telegram Bot<br/>7. Supports ChatGPT Plus<br/>8. Supports ChatGPT API<br/>9. Supports Bing Chat<br/>10. Supports Google Bard<br/>11. Supports poe.com web<br/>12. Supports ERNIE Bot web<br/>13. Supports ChatGLM-6B local |
| QQ ChatGPT Bot-02 | [QChatGPT](https://github.com/RockChinQ/QChatGPT) | 2.2k | High-stability, low-coupling, plugin-supported, multi-model adapted ChatGPT/NewBing QQ Bot! | 1. Supports GPT-4, New Bing<br/>2. Supports chat, drawing models, higher playability<br/>3. Private/Group chat blacklist mechanism |
| WhatsApp ChatGPT Bot | [whatsapp-gpt](https://github.com/danielgross/whatsapp-gpt) | 2.9k | Quickly integrate ChatGPT into WhatsApp | 1. Chatbot |
| Feishu ChatGPT Bot-01 | [feishu-chatgpt](https://github.com/Leizhenpeng/feishu-chatgpt) | 3.7k | Feishu × (GPT-3.5 + DALL·E + Whisper) = Fei-sheng (Flying) Work Experience | 1. 🚀 Voice chat, role-playing, multi-topic discussion, image creation, spreadsheet analysis, document export 🚀 |
| Feishu ChatGPT Bot-02 | [ChatGPT-Feishu](https://github.com/bestony/ChatGPT-Feishu) | 836 | ChatGPT Bot prepared for Feishu | 1. Simple version |
| DingTalk ChatGPT Bot | [chatgpt-dingtalk](https://github.com/eryajf/chatgpt-dingtalk) | 1.5k | 🔔 DingTalk & 🤖 GPT-3.5 boosts your work efficiency 🚀 Private/Group chat modes, role-playing, image creation 🚀 | 1. Private chat with bot<br/>2. Help list<br/>3. Switch modes<br/>4. Check balance<br/>5. Daily questions<br/>6. Built-in prompt chat<br/>7. Generate images<br/>8. GPT-4 |
| LINE ChatGPT Bot-01 | [gpt-ai-assistant](https://github.com/memochou1993/gpt-ai-assistant) | 5.0k | Integrate ChatGPT chatbot into LINE | 1. Supports role shaping<br/>2. Supports custom Prompt templates<br/>3. Supports text-to-image |
| LINE ChatGPT Bot-02 | [ChatGPT-Line-Bot](https://github.com/TheExplainthis/ChatGPT-Line-Bot) | 624 | An open-source library allowing you to integrate ChatGPT into Line | 1. Supports text-to-image<br/>2. Summarize YouTube videos & new articles |
| Slack ChatGPT Bot | [myGPTReader](https://github.com/madawei2699/myGPTReader) | 3.7k | myGPTReader is a Slack bot. | 1. Can read any webpage, e-book, video (YouTube) or file, and summarize via ChatGPT. It can also converse with you via voice. |
| Teams ChatGPT Bot | [openai-teams-bot](https://github.com/formulahendry/openai-teams-bot) | 89 | An OpenAI Teams Bot app that lets you chat with OpenAI API in Microsoft Teams, similar to ChatGPT Teams Bot app. | |


### GPT Tools

#### GPT Tools - Documents

| Name | GitHub | Stars | Description | Features |
|------------| --- |------| --- |--------------------------------------------------------------------------------------------------------------------------------------|
| Paper Summary | [ChatPaper](https://github.com/kaixindelele/ChatPaper) | 9.5k | Use ChatGPT for paper summarization, polishing, review, and review response | 1. Paper summarization, polishing, review, and review response |
| Paper Chat | [researchgpt](https://github.com/mukulpatnaik/researchgpt) | 2.7k | An open-source LLM research assistant that allows you to chat with research papers | Upload papers and chat with them. |
| PDF Chat-01 | [gpt4-pdf-chatbot-langchain](https://github.com/mayooear/gpt4-pdf-chatbot-langchain) | 7.3k | PDF Chatbot | 1. Build a ChatGPT chatbot for multiple large PDF files using the new GPT-4 API. |
| PDF Chat-02 | [pdfGPT](https://github.com/bhaskatripathi/pdfGPT) | 1.1k | PDF GPT allows you to chat with PDF file contents using GPT capabilities. The only open-source solution to convert your PDF files into a chatbot! | 1. Chat based on CPT and uploaded PDF files |
| PDF Summary | [DocsGPT](https://github.com/arc53/DocsGPT) | 4.6k | ChatGPT Document Reader | 1. Supports PDF summarization<br/>2. Supports sharing to Discord |
| PPT Generation | [chat-gpt-ppt](https://github.com/williamfzc/chat-gpt-ppt) | 540  | Automatically generate PPTs using ChatGPT | 1. One-click PPT generation from titles<br/>2. Supports multiple languages |
| PDF Reading | [ebook-GPT-translator](https://github.com/jesselau76/ebook-GPT-translator) | 846  | Read PDF & DOCX files in various language styles | This tool helps users convert text from one format to another, and translate it into another language using OpenAI API (model=gpt-3.5-turbo). Currently supports PDF, DOCX, MOBI, EPUB format conversion & translation to EPUB/text files, translating text into multiple languages. |
| Markdown Docs | [markprompt](https://github.com/motifland/markprompt) | 1.6k | Use GPT-4 to read Markdown documents | 1. Scans Markdown, Markdoc, and MDX files in GitHub repos and creates embeddings for prompt generation |
| Doc QA Generation | [auto-evaluator](https://github.com/PineappleExpress808/auto-evaluator) | 346  | Input documents to auto-generate questions, answers, and scores | 1. Auto-generate Q&A<br/>2. Score responses relative to answers<br/>3. Supports JSON, PDF, TXT formats |


#### GPT Tools - Programming

| Name | GitHub | Stars | Description | Features |
| --- | --- | --- | --- | --- |
| Git Tool-02 | [opencommit](https://github.com/di-sukharev/opencommit) | 3.0k | Submit commits with ChatGPT | Auto-generates clear, comprehensive, and descriptive commit messages |
| Git Tool-01 | [gptcommit](https://github.com/zurawiki/gptcommit) | 2.0k | Submit commits with ChatGPT | git prepare-commit-msg hook to write commit messages with GPT-3. Easily generate clear, comprehensive, and descriptive commit messages |
| GitHub Bot | [ChatGPT-ProBot](https://github.com/oceanlvr/ChatGPT-ProBot) | 331 | A GitHub bot based on ChatGPT | |
| Error Detection-01 | [wolverine](https://github.com/biobootloader/wolverine) | 4.1k | Run scripts with Wolverine; when they crash, GPT-4 edits them and explains the errors. It repeatedly reruns until fixed, even with many errors. | |
| Error Detection-02 | [stackexplain](https://github.com/shobrook/stackexplain) | 455 | Explain your error messages in simple English using ChatGPT | Run Python scripts with stackexplain command, auto-detects errors and provides correct fixes |
| SQL Client | [sqlchat](https://github.com/sqlchat/sqlchat) | 1.5k | SQL Chat is a chat-based SQL client that uses natural language to query databases. | 1. Supports MySQL and PostgreSQL |
| Code Search Engine | [bloop](https://github.com/BloopAI/bloop) | 3.6k | bloop is a code search engine that uses GPT-4 to answer questions about your code. Search local & remote repos using natural language, regex, and filter queries | 1. Regex search<br/>2. Sync local & GitHub repos |
| Code Generation | [aiac](https://github.com/gofireflyio/aiac) | 2.4k | CLI code generator | 1. Generate IaC<br/>2. Generate Docker & K8s configs<br/>3. Generate CI/CD<br/>4. Generate SQL |
| Language Translation | [ai-code-translator](https://github.com/mckaywrigley/ai-code-translator) | 2.8k | Translate code from one language to another using AI. | |


#### GPT Tools - Audio/Video

| Name | GitHub | Stars | Description | Features |
|-------| --- |------|-----------------------------------------|--------------------------------------------------------|
| Video Summary | [BibiGPT](https://github.com/JimmyLv/BibiGPT) | 2.9k | One-click summary for audio/video content: Bilibili, YouTube, Web, Podcast, Meeting, Local files, etc. | In development: Supports Web, Podcast, Meeting, Local A/V files input, Prompts & outputs continuously iterating |
| Video Chat | [Ask-Anything](https://github.com/OpenGVLab/Ask-Anything) | 906  | ChatGPT with video understanding! | 1. Supports miniGPT-4, StableLM, and MOSS |
| Voice-01 | [AudioGPT🔥](https://github.com/AIGC-Audio/AudioGPT) | 3.6k | Understands and generates speech, music, sound, and talking heads | 1. Supports singing<br/>2. Generates BGM from images<br/>3. Generates sound effects |
| Voice-02 | [speechgpt](https://github.com/hahahumble/speechgpt) | 2.1k | SpeechGPT is a web app allowing voice chat with ChatGPT, oral practice | 1. Mobile-adapted<br/>2. Supports 100+ languages<br/>3. Voice practice partner<br/>4. Integrated Azure voice service |
| Voice-03 | [chat-with-gpt](https://github.com/cogentapps/chat-with-gpt) | 1.3k | An open-source ChatGPT voice application | 1. Integrated ElevenLabs voice service<br/>2. Supports Docker deployment |
| Voice-04 | [polyglot](https://github.com/liou666/polyglot) | 494  | Polyglot is a desktop language practice app based on ChatGPT and Azure. | 1. Multi-language oral practice<br/>2. Intelligent speech synthesis<br/>3. Intelligent conversation features |


#### GPT Tools - Charts

| Name | GitHub | Stars | Description | Features |
|-----|---------------------------------------------------------|------|--------------------| --- |
| Charts | [ chart-gpt]( https://github.com/whoiskatrin/chart-gpt) | 1.4k | AI tool for building charts based on text input. | |


#### GPT Tools - Testing

| Name | GitHub | Stars | Description | Features |
|--------|---------------------------------------------------------|-----|---------------------------------| --- |
| Penetration Testing Tool | [ PentestGPT]( https://github.com/GreyDGL/PentestGPT) | 845 | PentestGPT is a GPT-4 empowered penetration testing tool. | |


#### GPT Tools - General

| Name | GitHub | Stars | Description | Features |
| --- | --- | --- | --- | --- |
| Scenario Bot-01 | [ai-anything](https://github.com/KeJunMao/ai-anything) | 422 | Create chatbots for various scenarios | 1. Writing assistant<br/>2. Code interpreter<br/>3. Daily report generator, etc. |
| Scenario Bot-02 | [OpenGpt](https://github.com/futantan/OpenGpt) | 3.3k | Create your own ChatGPT app in seconds | 1. Create chatbots for various scenarios like Xiaohongshu, daily reports, etc. |
| General-01 | [Portal](https://github.com/lxfater/Portal) | 1.7k | Send any selected text to ChatGPT via keyboard shortcut for processing, then return results to clipboard/cursor (typewriter effect). Operate ChatGPT in any software. | 1. Highlight translate in any software<br/>2. Custom prompt templates<br/>3. Conversation management & conversation graph generation |


#### GPT Tools - Others

| Name | GitHub | Stars | Description | Features |
|---------| --- |------| --- |-----------------------------------------------------------------------------|
| Room Design | [roomGPT](https://github.com/Nutlope/roomGPT) | 6.8k | Upload a photo of your room and generate your dream room with AI. | Just take a photo of your room or a 3D render, upload it, and AI will generate a dream room concept. (Strictly belongs to the image generation domain) |
| Structural Knowledge | [GraphGPT](https://github.com/varunshenoy/GraphGPT) | 3.2k | Natural Language → Structured Knowledge | 1. GraphGPT converts unstructured natural language into knowledge graphs. Input movie summaries, confusing Wikipedia paragraphs, or video transcripts to generate visual graphs of entities and relationships. |
| Interview Assist | [cheetah](https://github.com/leetcode-mafia/cheetah) | 2.0k | Assist remote interviews with GPT and Whisper | |
| Storytelling | [ChineseAiDungeonChatGPT](https://github.com/bupticybee/ChineseAiDungeonChatGPT) | 1.2k | Chinese AI Dungeon, directly uses OpenAI's ChatGPT API for storytelling | |
| AR Experience | [ChatARKit](https://github.com/trzy/ChatARKit) | 335  | Create AR experiences using natural language with ChatGPT | 1. Based on Sketchfab 3D model website |
| Apple Health | [HealthGPT](https://github.com/StanfordBDHG/HealthGPT) | 1.2k | Query Apple Health data using natural language 💬🩺 | 1. Integrates with Apple Health app for seamless first-party data usage<br/>2. Out-of-the-box support for querying sleep, steps, active energy, exercise minutes, heart rate, and weight. |


### GPT Plugins

#### GPT Plugins - Official

| Name | GitHub | Stars | Description | Features |
| --- | --- | --- | --- | --- |
| ChatGPT Retrieval Plugin | [chatgpt-retrieval-plugin](https://github.com/openai/chatgpt-retrieval-plugin) | 14.4k | The ChatGPT Retrieval Plugin lets you easily search and find personal or work documents by asking questions in everyday language. | Performs semantic search and retrieval on personal or organizational documents. Allows users to fetch the most relevant document snippets from data sources (files, notes, emails) by asking questions or expressing needs in natural language. Enterprises can use this plugin to provide internal documents to employees via ChatGPT. |


#### GPT Plugins - Browser

| Name | GitHub | Stars | Description | Features |
|-----------------| --- |-----| --- |--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| General Plugin-01 | [chatGPTBox](https://github.com/josStorer/chatGPTBox) | 6.7k | Deeply integrate ChatGPT into your browser | 1. Invoke chat dialog anywhere on any page<br/>2. Supports mobile devices<br/>3. Summarize any page via right-click menu<br/>4. Selection tool & right-click menu for various needs like translation, summary, polishing, sentiment analysis, paragraph splitting, code explanation, inquiry<br/>5. Supports reddit, quora, youtube, github, gitlab, stackoverflow, zhihu, bilibili, etc. |
| General Plugin-02 | [browser-extension](https://github.com/TaxyAI/browser-extension) | 4.0k | Automate your browser with GPT-4 | 1. Supports automation for GitHub, Netflix, OpenAI, calendar, etc. |
| Search Plugin | [chatgpt-google-extension](https://github.com/wong2/chatgpt-google-extension) | 12.9k | Show ChatGPT responses next to Google search results | 1. Display ChatGPT search content on the right<br/>2. Custom trigger modes<br/>3. Supports language switching |
| Textbox Plugin | [chatgpt-chrome-extension](https://github.com/gragland/chatgpt-chrome-extension) | 2.5k | Integrate ChatGPT into every textbox on the internet! | 1. Right-click "Ask ChatGPT" in textboxes<br/>2. Use it to write tweets, edit emails, fix code bugs, or anything else you need |
| Textbox Plugin - Twitter | [tweetGPT](https://github.com/yaroslav-n/tweetGPT) | 566 | ChatGPT Browser Extension - Twitter Web | 1. Generate tweets and replies in Twitter web |
| Translation Plugin-01 | [openai-translator](https://github.com/yetone/openai-translator) | 14.8k | Cross-platform desktop app & browser extension for highlighting & translating text based on ChatGPT API. | 1. Highlight & translate |
| Translation Plugin-02 | [immersive-translate](https://github.com/immersive-translate/immersive-translate) | 5.8k | Immersive bilingual web translation extension. | 1. Bilingual display, Chinese-English comparison.<br/>2. Custom optimized for mainstream sites like Twitter, Reddit, Discord, Gmail, Telegram, Youtube, Hacker News, etc.<br/>3. Supports PDF & EPUB ebook bilingual translation, creation & export.<br/>4. Supports mobile |
| Download Plugin | [ChatGPT-pdf](https://github.com/liady/ChatGPT-pdf) | 1.2k | A Chrome extension to download your ChatGPT history as PNG, PDF, or shareable link. | 1. Download ChatGPT official site chat history as PNG |
| ChatGPT Enhancement-01 | [chatgpt-advanced](https://github.com/qunash/chatgpt-advanced) | 4.6k | A browser extension that enhances your ChatGPT prompts with web results. | 1. Adds web access to ChatGPT. Get more relevant and up-to-date answers from the bot! |
| ChatGPT Enhancement-02 | [superpower-chatgpt](https://github.com/saeedezzati/superpower-chatgpt) | 501 | A browser extension adding missing features like folders, search, and community prompts to ChatGPT | 1. Supports folders & sorting<br/>2. Search highlighting |
| Voice Plugin-01 | [talk-to-chatgpt](https://github.com/C-Nedelcu/talk-to-chatgpt) | 977 | Talk to ChatGPT AI with your voice and listen to its answers via voice. | 1. Voice chat with ChatGPT!<br/>2. Supports multiple languages |
| Voice Plugin-02 | [assistant-chat-gpt](https://github.com/idosal/assistant-chat-gpt) | 152 | Embed ChatGPT as a hands-free voice assistant. | 1. AssistantGPT supports 60+ languages & dialects. Choose your native language & custom trigger phrase (configurable in options) |
| Share Plugin | [sharegpt](https://github.com/domeccleston/sharegpt) | 1.1k | Easily share permanent links to ChatGPT conversations to https://sharegpt.com/ | 1. One-click share your ChatGPT conversations to https://sharegpt.com |
| Reading Plugin | [chatgpt-arxiv-extension](https://github.com/hunkimForks/chatgpt-arxiv-extension) | 483 | Use ChatGPT for arxiv papers | 1. Helps you read arxiv papers, provides annotations in some places |
| Summary Plugin-01 | [summarize.site](https://github.com/clmnin/summarize.site) | 575 | Summarize webpages using OpenAI ChatGPT | |
| Summary Plugin-02 | [chatgpt-google-summary-extension](https://github.com/sparticleinc/chatgpt-google-summary-extension) | 612 | Displays ChatGPT summaries next to Google Search & YouTube, also supports Yahoo, GitHub, Bing, etc. | |
| Summary Plugin - YouTube | [YouTube\_Summary\_with\_ChatGPT](https://github.com/kazuki-sf/YouTube_Summary_with_ChatGPT) | 534 | Get YouTube video transcripts & summaries via OpenAI's ChatGPT AI. | 1. One-click summarize YouTube video content |


#### GPT Plugins - Third-Party Apps

| Name | GitHub | Stars | Description | Features |
| --- | --- | --- | --- | --- |
| Editor - VSCode | [chatgpt-vscode](https://github.com/mpociot/chatgpt-vscode) | 4.4k | A VSCode extension that allows you to use ChatGPT | 1. Query ChatGPT via sidebar input box using code snippets from the editor<br/>2. Right-click code selection & run context menu shortcuts<br/>3. View ChatGPT responses in a panel next to the editor |
| Editor - Neovim | [ChatGPT.nvim](https://github.com/jackMort/ChatGPT.nvim) | 1.6k | Neovim plugin for interacting with OpenAI GPT-3 chatbot | 1. Command opens interaction window<br/>2. Supports Awesome ChatGPT Prompts instructions |
| Editor - IDA Pro | [Gepetto](https://github.com/JusticeRage/Gepetto) | 2.1k | IDA Pro plugin integrated with ChatGPT API | 1. Supports function explanation<br/>2. Supports variable renaming |
| Editor - JetBrains | [JetBrains-插件](https://github.com/dromara/ChatGPT) | 729 | A plugin supporting ChatGPT on JetBrains IDEs | |
| Editor - IntelliJ | [intellij-chatgpt](https://github.com/LiLittleCat/intellij-chatgpt) | 101 | A plugin integrating ChatGPT and other third-party mirror sites into JetBrains IDEs. | 1. Integrates free third-party mirror sites, easy to update. |
| Productivity - Raycast | [chatgpt-raycast](https://github.com/abielzulio/chatgpt-raycast) | 474 | A ChatGPT plugin for Raycast | 1. Invoke ChatGPT directly via Mac shortcuts<br/>2. Custom conversation instructions |
| Google Docs | [docGPT](https://github.com/cesarhuret/docGPT) | 523 | ChatGPT directly in Google Docs as an editor plugin | 1. ChatGPT integrated directly into Google Docs<br/>2. Select text & one-click send to ChatGPT |
| Kubernetes-01 | [kubernetes-chatgpt-bot](https://github.com/robusta-dev/kubernetes-chatgpt-bot) | 579 | Solve Kubernetes issues with ChatGPT | 1. Send Prometheus alerts directly to ChatGPT to ask how to fix them<br/>2. Depends on observability tool Robusta |
| Kubernetes-02 | [kubectl-ai](https://github.com/sozercan/kubectl-ai) | 672 | A kubectl plugin that generates & applies Kubernetes manifests using OpenAI GPT | 1. Generate Kubernetes configs with natural language |
| GitHub-01 | [ChatGPT-CodeReview](https://github.com/anc95/ChatGPT-CodeReview) | 1.6k | GitHub code review bot | 1. Auto-review code with ChatGPT<br/>2. Check your PRs with ChatGPT |
| GitHub-02 | [chatgpt-action](https://github.com/kxxt/chatgpt-action) | 498 | GitHub code review plugin | 1. Auto-review code with ChatGPT<br/>2. Check your PRs with ChatGPT |
| Xiaomi AI Speaker | [xiaogpt](https://github.com/yihong0618/xiaogpt) | 2.7k | Integrate ChatGPT into Xiaomi AI Speakers | 1. Play ChatGPT responses via Xiaomi AI speaker |
| 3D Software Blender | [BlenderGPT](https://github.com/gd3kr/BlenderGPT) | 3.2k | Integrate ChatGPT into Blender | 1. Quickly build 3D models just by inputting text |
| Siri | [ChatGPT-Siri](https://github.com/Yue-Yang/ChatGPT-Siri) | 2.6k | Launch "Shortcuts" via Siri to connect to ChatGPT API, turning Siri into an AI chat assistant | 1. Supports continuous conversation<br/>2. Configure system prompt<br/>3. Save chat history |


### Open Source GPT Alternative Bots 🔥🔥🔥

| GitHub | Stars | Description | Features |
| --- |-----| --- | --- |
| [gpt4all](https://github.com/nomic-ai/gpt4all) | 27.3k | A chatbot trained on a massive clean dataset of assistant data, including code, stories, and conversations | 1. Local training & tuning |
| [gpt4all-ui](https://github.com/nomic-ai/gpt4all-ui) | 1k  | UI interface for gpt4all | 1. Local training, tuning, and usage via UI |
| [Open-Assistant](https://github.com/LAION-AI/Open-Assistant) | 22.0k | OpenAssistant is a chat-based assistant that can understand tasks, interact with third-party systems, and dynamically retrieve information. | Open Assistant is a project aimed at making chat-based large language models accessible to everyone. |
| [stanford\_alpaca](https://github.com/tatsu-lab/stanford_alpaca) | 19.8k | Stanford's Alpaca model | |
| [DeepSpeed Chat🔥](https://github.com/microsoft/DeepSpeed) | 15.6k | Microsoft's open-source one-click RLHF training, speeding up and saving 15x costs for ChatGPT-like models, helping users easily train ChatGPT-like LLMs, making personal ChatGPT possible for everyone. | |
| [ChatGLM-6B](https://github.com/THUDM/ChatGLM-6B) | 16.0k | Developed by Tsinghua University, ChatGLM-6B is an open-source bilingual (Chinese/English) dialogue language model | 1. 6.2 billion parameters<br/>2. Users can deploy locally on consumer-grade GPUs (minimum 6GB VRAM at INT4 quantization) |
| [minGPT](https://github.com/karpathy/minGPT) | 14.3k | A minimal PyTorch implementation of OpenAI GPT (Generative Pretrained Transformer) by Karpathy, very clean code, suitable for hands-on GPT model learning. | |
| [FastChat](https://github.com/lm-sys/FastChat) | 12.5k | An open platform for training, serving, and evaluating LLM-based chatbots. (Vicuna) | 1. Stanford collaborated with CMU, UC Berkeley, etc. to release the 13B parameter Vicuna model, achieving 90% of ChatGPT's performance for just $300. |
| [MiniGPT-4🔥](https://github.com/Vision-CAIR/MiniGPT-4) | 9.9k | Enhancing vision-language understanding (image recognition) with advanced LLMs | 1. Recognize images and converse |
| [alpaca-lora](https://github.com/tloen/alpaca-lora) | 9.2k | Lightweight open-source implementation of ChatGPT, Alpaca-LoRA | 1. Uses lightweight LoRA model<br/>2. Only trains a small portion of parameters to achieve results comparable to Stanford Alpaca<br/>3. Requires RTX 4090 to run |
| [FreedomGPT](https://github.com/ohmplatform/FreedomGPT) | 796 | A React-based program that runs FreedomGPT LLM locally (offline & private) on Mac & Windows using a chat interface (based on Alpaca LoRA) | |
| [stableLM🔥](https://github.com/stability-AI/stableLM) | 8.1k | Stability AI (makers of Stable Diffusion) releases & opensources their trained LLM, StableLM | The released StableLM is trained on a larger open-source dataset, The Pile, containing info from Wikipedia, Stack Exchange, PubMed, etc. 3x the scale of The Pile with 1.5T tokens, giving it high performance in conversation & coding. Currently has 3B-7B params, vs GPT-3's 175B. |
| [OpenChatKit](https://github.com/togethercomputer/OpenChatKit) | 7.5k | Created by ex-OpenAI team, OpenChatKit provides a powerful open-source foundation for creating specialized & general chatbots for various apps. | 1. 2B parameter language model<br/>2. Users just need to prepare their dataset & fine-tune using OpenChatKit recipes for high-precision results. |
| [text-generation-webui](https://github.com/oobabooga/text-generation-webui) | 7.3k | A gradient web UI for running large language models (GPT-J 6B, OPT, GALACTICA, LLaMA, Pygmalion) | |
| [PaLM-rlhf-pytorch](https://github.com/lucidrains/PaLM-rlhf-pytorch) | 6.3k | Implement RLHF (Reinforcement Learning from Human Feedback) on top of PaLM architecture. Basically ChatGPT, but with PaLM. | |
| [ChatRWKV](https://github.com/BlinkDL/ChatRWKV) | 5.7k | ChatRWKV is an open-source project benchmarking ChatGPT, aiming to be the "Stable Diffusion for large language models" | |
| [dolly](https://github.com/databrickslabs/dolly) | 4.4k | Databricks' Dolly is a large language model trained on the Databricks ML platform | 1. Dolly uses Alpaca data to fine-tune the open-source EleutherAI 6B param model from 2 years ago |
| [Chinese-LLaMA-Alpaca](https://github.com/ymcui/Chinese-LLaMA-Alpaca) | 4.1k | Chinese LLaMA & Alpaca LLMs + Local Deployment | 1. 🚀 Open-sourced Chinese LLaMA pre-trained on Chinese text data 🚀 Open-sourced Chinese Alpaca fine-tuned with instructions 🚀 Quickly deploy & experience quantized models on laptops/PCs |
| [MOSS🔥](https://github.com/OpenLMLab/MOSS) | 717 | China's first ChatGPT-like model: Fudan University MOSS, runs on RTX 3090 | |
| [BELLE](https://github.com/LianjiaTech/BELLE) | 3.7k | Open-source Chinese dialogue LLM | 1. Based on open-source pre-trained LLMs (BLOOM, LLaMA, etc.), optimized for Chinese. Model tuning only uses data generated by ChatGPT (no other data). |
| [trlx](https://github.com/carperai/trlx) | 2.9k | A repo for distributed training of language models via RLHF | 1. Supports online RL up to 20B params & offline RL for larger models. Basically the project used to fine-tune GPT into ChatGPT |
| [lit-llama](https://github.com/Lightning-AI/lit-llama) | 2.4k | Lightning-AI's implementation of LLaMA based on nanoGPT. Supports quantization, LoRA fine-tuning, pre-training. | |
| [LLaMA-Adapter](https://github.com/ZrrSkywalker/LLaMA-Adapter) | 2.1k | Efficiently fine-tune a chatbot: LLaMA-Adapter🚀 | 1. Fine-tune LLaMA following instructions with 1.2M params in 1 hour |
| [KoboldAI-Client](https://github.com/KoboldAI/KoboldAI-Client) | 1.7k | KoboldAI - Your gateway to GPT writing | A browser-based frontend for AI-assisted writing with multiple local & remote AI models |
| [ChatYuan](https://github.com/clue-ai/ChatYuan) | 1.3k | Domestic bilingual (CN/EN) functional dialogue LLM: ChatYuan | 1. ChatYuan-large-v2 is one of the lightweight, high-quality models in the ChatYuan series. Users can run inference on consumer GPUs, PCs, or even phones (INT4 min 400M). |
| [wenda](https://github.com/l15y/wenda) | 801 | Wenda: A large language model calling platform | 1. Currently supports: ChatGLM-6B, ChatRWKV, ChatYuan. 2. Knowledge base auto-retrieval 3. Supports online parameter adjustment |
| [minChatGPT](https://github.com/ethanyanjiali/minChatGPT) | 114 | Mini ChatGPT, a minimal example aligning LLMs with ChatGPT-like RLHF | |


### Domain-Specific Bots

| Name | GitHub | Stars | Description | Features |
|---------| --- |------| --- |-----------------------------------------------------------------------------|
| Biomedical Bot | [BioGPT](https://github.com/microsoft/BioGPT) | 3.7k | Large language model based on biomedical research literature by Microsoft team | 1. Extract biomedical entities like genes or diseases<br/>2. Chatbot answering biomedical questions<br/>3. Summarization & auto-completion in biomedical domain |
| Doctor Bot | [ChatDoctor](https://github.com/Kent0n-Li/ChatDoctor) | 2.3k | Medical chat model improved upon LLaMA using medical domain knowledge | 1. Training data from 200k real patient-doctor dialogues on HealthCareMagic.com & 26k on icliniq.com |
| Legal Bot | [law-cn-ai🔥](https://github.com/lvwzhen/law-cn-ai) | 1.9k | AI Legal Assistant | 1. Based on GPT, fixed-domain bot using embeddings vector database |


### Prompt Instructions

| GitHub | Stars | Description | Features |
| --- | --- | --- | --- |
| [awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts) | 64.1k | ChatGPT Prompt collection for better usage | Various scenario conversation tuning |
| [awesome-chatgpt-prompts-zh](https://github.com/PlexPt/awesome-chatgpt-prompts-zh) | 29.9k | ChatGPT Prompt collection (Chinese) for better usage | Various scenario conversation tuning (Chinese) |
| [Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 23.8k | Prompt Engineering | Teaches how to tune & train AI |
| [ChatGPT-Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut) | 3.3k | ChatGPT shortcuts to double productivity | Categorized by domain & function, supports tag filtering, keyword search & one-click copy. |
| [ChatGPT\_DAN](https://github.com/0xk1h0/ChatGPT_DAN) | 1.5k | ChatGPT "Jailbreak" prompts | |
| [Awesome-ChatGPT-prompts-ZH\_CN](https://github.com/L1Xu4n/Awesome-ChatGPT-prompts-ZH_CN) | 1.4k | How to tune ChatGPT into a Catgirl | |
| [ChatGPT-Data-Science-Prompts](https://github.com/travistangvh/ChatGPT-Data-Science-Prompts) | 562 | ChatGPT "Data Science" prompts | |
| [The-Art-of-Asking-ChatGPT](https://github.com/ORDINAND/The-Art-of-Asking-ChatGPT-for-High-Quality-Answers-A-complete-Guide-to-Prompt-Engineering-Technique) | 375 | How to ask ChatGPT for high-quality answers: A complete guide to prompt engineering techniques | |


### Others (Platforms, Reverse Engineering)

| GitHub | Stars | Description | Features |
| --- |-------| --- |-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Reverse ChatGPT](https://github.com/acheong08/ChatGPT) | 23.5k | ChatGPT Reverse Engineering | Extract ChatGPT API |
| [Reverse EdgeGPT](https://github.com/acheong08/EdgeGPT) | 5.3k  | NewBing Reverse Engineering | Extract NewBing API |
| [langchain](https://github.com/hwchase17/langchain) | 2.3k  | Develop your own ChatGPT apps: langchain | Helps developers combine LLMs with other compute or knowledge sources to create more powerful applications. |
| [KeepChatGPT](https://github.com/xcanwin/KeepChatGPT) | 1.8k  | Make ChatGPT usage more efficient & smooth, perfectly solves ChatGPT network errors, no more frequent refreshing | Solves these errors: (1) NetworkError when attempting to fetch resource. (2) Something went wrong. If this issue persists please contact us through our help center at help.openai.com. (3) This content may violate our content policy. (4) Conversation not found. |
| [GPTCache](https://github.com/zilliztech/GPTCache) | 914   | Provides a semantic caching layer for various LLM apps using vector DB tech, caching LLM responses to significantly reduce retrieval time, lower API call costs, and improve app scalability | 1. Plugin-type design, multiple modules support customization (embedding, storage, similarity evaluation, pre/post-request processing) 2. Adapts to multiple OpenAI interfaces (ChatComplete/Complete, etc.), integrated into LangChain 3. Multiple request parameters for different scenarios (cache on/off, similarity search, multi-level cache, etc.) |
| [gpt4free🔥](https://github.com/xtekky/gpt4free) | 5.5k  | This repo provides reverse-engineered third-party APIs for GPT-4/3.5 from various websites. | 1. E.g., poe.com, writesonic.com, etc. |
| [Domestic Mirror Collection-01](https://github.com/xx025/carrot) | 8k    | Collects free Chinese ChatGPT mirrors & alternatives | |
| [Domestic Mirror Collection-02](https://github.com/GentleLemon/ChatGPT-Anything) | 26    | Collects free Chinese ChatGPT mirrors & alternatives | |



---


Related Resources
----


* [ChatGPT Chinese Guide](https://github.com/yzfly/awesome-chatgpt-zh)
* [Open-source ChatGPT Alternatives List](https://github.com/nichtdax/awesome-totally-open-chatgpt)
* [ChatGPT Tools, Demos, Documentation List](https://github.com/humanloop/awesome-chatgpt)



---


Contributing
--


This awesome-open-gpt is a personal collection of interesting GPT-related open-source projects. Welcome to Star⭐️ and submit PRs.



---


Technical Exchange
--

<img src='./images/vx.png' width=60%  alt=""/>

**Recommended to follow the WeChat Official Account 【掘金人工智能AI】, updates will be pushed to everyone第一时间 (first thing in the morning).**



---
