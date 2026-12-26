<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:F7C118&height=170&section=header&text=AI%20%2F%20ML%20Engineering&fontSize=38&fontColor=FFFFFF&fontAlignY=36&desc=Applied%20AI%20%C3%97%20Data%20Systems%20%C3%97%20Quant%20Research&descAlignY=58&descSize=15" />

### Hi there 👋

I'm building applied AI, data systems, and quantitative research tools.

### Projects

- **[TalkGrade](https://talkgrade.com)**: AI-powered speaking feedback for English learners, starting with TOEFL iBT Speaking. It combines speech recognition, rubric-guided LLM scoring, and personalized feedback to help learners understand what went wrong and how to improve.
- **PatternLab**: a quantitative market analysis tool for finding recurring price patterns and examining what happened after similar setups in the past. It brings together similarity search, technical patterns, macro factors, and historical backtesting, with natural-language summaries for multi-asset review. [Demo](https://youtu.be/P13LC6G7PQg)
- **[SemSearch](https://github.com/kuanlinb/semsearch)**: file search for macOS that finds files by meaning, not filename, across languages. It runs on the Mac itself with bge-m3 embeddings and Vision OCR, and can use a GPU on another machine to rerank results. On a public test set of 76 questions it puts the right file first for 60. [Demo](https://youtu.be/FPExL5MBMQY)
- **[AgentOTP](https://github.com/kuanlinb/agentotp)**: a self-hosted 2FA vault for AI agents on Cloudflare Workers. An agent asks for a code over MCP or REST, and I approve it on my phone with a passkey. It comes with a written [threat model](https://github.com/kuanlinb/agentotp/blob/main/THREAT_MODEL.md).
- **[colab-autostop](https://github.com/kuanlinb/colab-autostop)**: runs unattended Google Colab jobs that upload their own results and release their own VM when they finish, hang or reach a time cap.

### Merged open source contributions

- **[Hugging Face PEFT #4297](https://github.com/huggingface/peft/pull/4297)**: found that the AdaLoRA MetaMathQA benchmark used a 16 times smaller scaling factor than the LoRA entry it is compared with, and fixed the setting. In my runs test accuracy went from 36.2% to 41.4%.
- **[QuantLib-SWIG #966](https://github.com/lballabio/QuantLib-SWIG/pull/966)**: made QuantLib's GARCH(1,1) volatility model available through the SWIG bindings, with a Python test.
- **[yfinance #3088](https://github.com/ranaroussi/yfinance/pull/3088)**: deprecated `Ticker.fast_info`.

### Stack

<img src="https://skillicons.dev/icons?i=python,r,cpp,pytorch,sklearn,mysql,mongodb,docker,aws,git,linux" />

### Contact

Open to internships, research collaborations, and technical conversations.

<a href="mailto:kuanlinb.dev@gmail.com"><img src="https://img.shields.io/badge/Email-kuanlinb.dev%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:F7C118,100:0F172A&height=100&section=footer" />
