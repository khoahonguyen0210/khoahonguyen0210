<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=180&section=header&text=Khoa%20(Sogo)%20Ho%20Nguyen&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=32&desc=CS%20%40%20TAMU&descSize=18&descAlignY=52" alt="Khoa (Sogo) Ho Nguyen, CS @ TAMU" />

<img align="right" src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif" width="160" alt="Animated developer at a desk" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=4FB3BF&vCenter=true&width=560&lines=building+ai+and+ml+systems+end+to+end;training+models+%E2%86%92+serving+%E2%86%92+hardware;open+source%3A+executorch+%C2%B7+earth2studio+%C2%B7+garnet" alt="building ai and ml systems end to end" />

<img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Waving%20Hand.png" width="22" alt="" /> building ai and ml systems end to end, from training models to the backend, infrastructure, and hardware they run on.

`ai` · `machine learning` · `ml infrastructure` · `backend systems` · `gpu programming` · `embedded systems`

Email: khoahonguyen0210@gmail.com

<a href="https://www.linkedin.com/in/khoa-ho-nguyen"><img src="https://img.shields.io/badge/linkedin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="linkedin" /></a>
<a href="https://github.com/khoahonguyen0210"><img src="https://img.shields.io/badge/github-181717?style=for-the-badge&logo=github&logoColor=white" alt="github" /></a>

<br clear="right" />

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,50:203a43,100:2c5364&height=3" width="100%" alt="" />

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Writing%20Hand.png" width="28" alt="" /> open source

#### [pytorch/executorch ↗](https://github.com/pytorch/executorch/pull/26031) &nbsp;<sub>new feature</sub>

Added support for the split step inside LSTM layers to the XNNPACK backend, now in ExecuTorch main. LSTM models no longer switch back to fallback code and need **2** XNNPACK calls instead of **26**.

<sub>`python` `pytorch` `xnnpack`</sub>

#### [NVIDIA/earth2studio ↗](https://github.com/NVIDIA/earth2studio/pull/1426) &nbsp;<sub>new feature</sub>

Added the Hot-Dry-Windy Index, a wildfire risk score built from wind speed and how dry the air is, so users can get fire risk straight from a weather forecast.

<sub>`python` `pytorch`</sub>

#### [microsoft/garnet ↗](https://github.com/microsoft/garnet/pull/2439) &nbsp;<sub>new feature</sub>

Added the `WAIT` command, which lets an app pause until its latest writes are copied to backup servers, so the data survives if the main server goes down.

<sub>`c#` `.net`</sub>

#### [awslabs/mcp ↗](https://github.com/awslabs/mcp/pull/5170) &nbsp;<sub>tests</sub>

Added a test making sure the Postgres server's read-only mode blocks `gin_clean_pending_list`, a function that quietly changes data.

<sub>`python` `postgresql`</sub>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,50:203a43,100:2c5364&height=3" width="100%" alt="" />

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="28" alt="" /> projects

#### [handbridge ↗](https://github.com/khoahonguyen0210/HandBridge) &nbsp;<sub>computer vision · emg · embedded</sub>

Mouse control from webcam hand gestures or recorded wrist EMG, all on device, with one gesture engine that can also drive an ESP32 board. Profiling raised the frame rate from **9.8** to **16.4–19.5 fps**, and the EMG model runs in ONNX Runtime and ExecuTorch, **4×** smaller in INT8.

<sub>`python` `mediapipe` `onnx runtime` `executorch` `c` `libfuzzer` `esp32`</sub>

#### [text2sql ↗](https://github.com/khoahonguyen0210/text2sql) &nbsp;<sub>llm fine-tuning · serving</sub>

Qwen2.5-Coder-1.5B fine-tuned with QLoRA to turn questions into read-only SQL, raising accuracy on unseen databases from **64.2%** to **74.8%**. Served with vLLM at **16×** the throughput and to AI agents through MCP, and the safety check let **0** writes through in **11,312** tests.

<sub>`pytorch` `peft / qlora` `vllm` `fastapi` `postgresql` `mcp`</sub>

#### [ai earth intelligence ↗](https://github.com/khoahonguyen0210/Earth_intelligence) &nbsp;<sub>earth data q&amp;a · forecasting</sub>

Ask about the Earth in plain English and get answers from NASA satellite and weather data and NVIDIA Earth-2 forecasts, with every number checked. The daily GPU run is **39–47%** faster after profiling, ensembles run **1.9×** faster on two GPUs, and batching gives **4×** the serving throughput.

<sub>`xgboost` `pytorch` `cuda` `triton` `spring boot` `go` `kafka` `postgis`</sub>

#### [ai supply chain planner ↗](https://github.com/khoahonguyen0210/AI_Supply_Chain) &nbsp;<sub>forecasting · optimization</sub>

Forecasts demand, ranks suppliers, and finds the cheapest purchase plan, with a manager approving every order. Forecasts are **11%** more accurate than a simple average, plans cost **13%** less, and the assistant handles **90%** of new requests correctly.

<sub>`lightgbm` `pgvector` `spring boot` `next.js` `kubernetes` `terraform`</sub>

#### [distributed task processing ↗](https://github.com/khoahonguyen0210/Distributed_Task_Processing_Platform) &nbsp;<sub>job queue · autoscaling</sub>

Job queue for background work and LLM requests, where Redis Lua scripts keep two workers from taking the same job and KEDA scales workers and llama.cpp servers. **7,200 of 7,200** test jobs succeeded, and KEDA used **28%** less model-server time than fixed servers.

<sub>`fastapi` `redis` `lua` `kubernetes` `keda`</sub>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,50:203a43,100:2c5364&height=3" width="100%" alt="" />

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Handshake.png" width="28" alt="" /> collaborative engineering

#### [coral ↗](https://github.com/Andy-C18/Coral) &nbsp;<sub>co-project manager · Texas A&amp;M Coding Club</sub>

Leading a team of 40 to build a map app where students post activities at real places and find people to join.

<sub>`react` `typescript` `fastify` `postgresql` `docker`</sub>

#### airline demand forecasting &nbsp;<sub>Aggie Data Science Club × American Airlines</sub>

Built with a team of 50 for American Airlines: a model that forecasts monthly passengers on every route two years ahead from AA, FAA, and Census data, tested against a seasonal baseline. The data and results are under NDA.

<sub>`pandas` `scikit-learn` `gradient boosting` `xgboost`</sub>

#### cuda vision &nbsp;<sub>Texas A&amp;M Coding Club</sub>

Built with a team of 20: CUDA C++ versions of compute-heavy tasks, profiled and tuned to run faster than the CPU version.

<sub>`cuda` `c++` `profiling`</sub>

#### [leadflow ↗](https://github.com/Kwshal1/LeadFlow) &nbsp;<sub>Ignite 2026 Design Challenge · Salesforce</sub>

Built with a team of 4: an app that cleans messy sales data, scores every lead, assigns each one to the best-matching rep, and shows it all on a manager dashboard.

<sub>`python` `pandas` `streamlit`</sub>

#### [rollwatch ↗](https://github.com/khoahonguyen0210/rollwatch) &nbsp;<sub>HowdyHack</sub>

Built with a team of 4: a sensor pod for a baby's onesie that sounds an alarm and buzzes the parent's phone when the baby rolls onto their stomach. A prototype, not a medical device.

<sub>`c++` `esp32-s3` `bluetooth le` `javascript` `webrtc`</sub>

#### [sentinel ↗](https://github.com/khoahonguyen0210/AKY-Datathon) &nbsp;<sub>TAMU Datathon</sub>

Built with a team of 3: a security log investigation tool that flags events matching detection rules, draws the attack path, and writes a report where every conclusion cites its log line.

<sub>`fastapi` `react` `cytoscape.js` `grok api`</sub>

#### [yak poker bot ↗](https://github.com/khoahonguyen0210/YAK-poker-bot) &nbsp;<sub>TAMU Datathon</sub>

Built with a team of 3: a short-deck Omaha bot that simulates up to 400 opponent hands per decision inside a time budget and bets differently against aggressive or timid players.

<sub>`python` `numpy` `monte carlo`</sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer&animation=twinkling" alt="" />
