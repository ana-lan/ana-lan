<div align="center">

<img src="./profile/header.svg" width="100%" alt="Anagha Langhe · ML, Data and Software Engineer"/>

<br>

[![Portfolio](https://img.shields.io/badge/Portfolio-333?style=flat-square&logo=githubpages&logoColor=818cf8&labelColor=0d1117)](https://ana-lan.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-333?style=flat-square&logo=linkedin&logoColor=818cf8&labelColor=0d1117)](https://linkedin.com/in/anagha-langhe/)
[![Gmail](https://img.shields.io/badge/Email-333?style=flat-square&logo=gmail&logoColor=818cf8&labelColor=0d1117)](mailto:anagha12.langhe@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-333?style=flat-square&logo=github&logoColor=818cf8&labelColor=0d1117)](https://github.com/ana-lan)
[![LeetCode](https://img.shields.io/badge/LeetCode_Top_2.1%25-333?style=flat-square&logo=leetcode&logoColor=818cf8&labelColor=0d1117)](https://leetcode.com/u/a_lan/)
[![X](https://img.shields.io/badge/X-333?style=flat-square&logo=x&logoColor=818cf8&labelColor=0d1117)](https://x.com/ana_lan_)

</div>

<br>

## ⚡ Currently

- 🧑‍💻 Generative AI Engineer (volunteer) at **Saayam For All**: own launch capacity for 5 LLM-backed services, with prompt caching cutting rate-limited prompt tokens ~35%
- ⚡ Shipped **MarginKV**, a study of compressed, reusable KV caches for LLM rerankers: 4.2x smaller document KV within one nDCG@10 point on BEIR
- 🧮 Built **ThinkABR** at Meta's Global AI Developer Hackathon: when does self-hosting a 30B model beat paying per token?
- 🔥 Built **IgnitIQ** solo for NASA Space Apps 2026: plain-English Q&A over ISS fire experiments, every number checked against the data
- 💸 Shipped **Downshift**, an open-source CLI + GitHub Action on PyPI that finds which LLM calls can safely move to cheaper models
- 🔍 Digging into **mechanistic interpretability**: trained an SAE on GPT-2-small and built a live safety monitor from it
- 💼 Past experience across ML at DRDO (LiDAR-camera perception for an autonomous ground vehicle), real-time CV on edge devices at MIT-WPU × Capgemini, and TA'ing DSA at UT Dallas
- 🎓 MS in Computer Science from UT Dallas, open to full-time **ML / Data / Software Engineering** roles

<br>

## 🚀 Featured Projects

<table>
<tr>
<td colspan="2" valign="top">

**[MarginKV](https://github.com/ana-lan/marginkv)** &nbsp;·&nbsp; [results explorer](https://marginkv.vercel.app) &nbsp;·&nbsp; [🤗 model](https://huggingface.co/ana-lan/marginkv-qwen3-reranker-0.6b-docfirst)<br>
![4.2x smaller doc KV](https://img.shields.io/badge/4.2x-smaller_doc_KV-0d1117?style=flat-square&labelColor=818cf8) ![≤0.003 nDCG@10 drop](https://img.shields.io/badge/%E2%89%A40.003-nDCG%4010_drop-0d1117?style=flat-square&labelColor=818cf8) ![2x vLLM cache capacity](https://img.shields.io/badge/2x-vLLM_cache_capacity-0d1117?style=flat-square&labelColor=818cf8)<br>
Storage-efficient KV cache reuse for decoder-only reranking. Restructured Qwen3-Reranker-0.6B to read the document first so its KV cache is built once and reused across queries, with LoRA recovering nDCG@10 to within 0.005 of the original on BEIR. KIVI-style INT4 cut stored KV 3.2x with ≤0.001 nDCG@10 change, and INT4 plus 75% token pruning reached 4.2x within 0.003. On vLLM, FP8 KV doubled cache capacity and raised document reuse 1.3 to 1.4x, and a block-level cache simulator matched every measured hit rate.

`PyTorch` `Qwen3` `LoRA` `KV Cache Quantization` `vLLM` `Hugging Face`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[Downshift](https://github.com/ana-lan/downshift)** &nbsp;·&nbsp; [live demo](https://downshift-llm.vercel.app/) &nbsp;·&nbsp; [PyPI](https://pypi.org/project/downshift/)<br>
![18% projected savings](https://img.shields.io/badge/18%25-projected_savings-0d1117?style=flat-square&labelColor=818cf8) ![7.6x hidden spend surfaced](https://img.shields.io/badge/7.6x-hidden_spend_surfaced-0d1117?style=flat-square&labelColor=818cf8) ![PyPI + GitHub Action](https://img.shields.io/badge/PyPI-%2B_GitHub_Action-0d1117?style=flat-square&labelColor=818cf8)<br>
Cuts LLM costs per PR. Finds every OpenAI and Anthropic call in a Python repo via AST analysis, tests cheaper models against evals written for each call site (181 cases), recommends the safe downgrades, and posts the projected monthly cost change on every pull request. On the demo app, 3 of 8 call sites downgraded for an 18% projected saving with pass rate held steady. On mem0 and OrchestrAI, the agent audit surfaced up to 7.6x more projected spend than static analysis alone.

`Python` `AST Analysis` `LLM Evals` `GitHub Actions` `Ollama` `IBM Bob`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[ThinkABR](https://github.com/ana-lan/thinkABR)** &nbsp;·&nbsp; [live demo](https://thinkabr.vercel.app/)<br>
![333 tasks/hr](https://img.shields.io/badge/333-tasks%2Fhr-0d1117?style=flat-square&labelColor=818cf8) ![51% break-even load](https://img.shields.io/badge/51%25-break--even_load-0d1117?style=flat-square&labelColor=818cf8) ![1.5x from prefix caching](https://img.shields.io/badge/1.5x-from_prefix_caching-0d1117?style=flat-square&labelColor=818cf8)<br>
When does self-hosting beat an API? Served a 30B INT4 model on one L4 with vLLM running a data-pipeline triage agent. Breaks even with DeepInfra at ~51% utilization. Scaled 52 to 333 tasks/hr from 1 to 16 concurrent agents, and prefix caching (93-94% hit rate) alone gave 1.5x throughput. Built at Meta's Global AI Developer Hackathon.

`vLLM` `GPTQ INT4` `Python` `DuckDB` `Next.js`

</td>
<td width="50%" valign="top">

**[IgnitIQ](https://github.com/ana-lan/ignit-iq)** &nbsp;·&nbsp; [live demo](https://ignit-iq.vercel.app/)<br>
![15/15 live evals](https://img.shields.io/badge/15%2F15-live_evals-0d1117?style=flat-square&labelColor=818cf8) ![1.6s median response](https://img.shields.io/badge/1.6s-median_response-0d1117?style=flat-square&labelColor=818cf8) ![$0 to run](https://img.shields.io/badge/%240-to_run-0d1117?style=flat-square&labelColor=818cf8)<br>
Ask NASA's ISS fire experiments questions in plain English. A tool-calling agent answers from SQL over 1,999 test rows across 18 experiments, and every number must trace to a tool result. Passes 15/15 live evals (up from 7/15), 1.6s median response, runs at $0. Built solo for NASA Space Apps 2026.

`FastAPI` `DuckDB` `ONNX` `Next.js` `Docker` `Groq`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[ActivationLens](https://github.com/ana-lan/activation-lens)**<br>
![0.758 AUROC](https://img.shields.io/badge/0.758-AUROC-0d1117?style=flat-square&labelColor=818cf8) ![6x lower overhead](https://img.shields.io/badge/6x-lower_overhead-0d1117?style=flat-square&labelColor=818cf8)<br>
Mechanistic interpretability on GPT-2-small: trained a sparse autoencoder on the layer-6 residual stream, cut dead-feature collapse from 52-82% to 0.77%, then built a live per-token safety monitor (0.758 AUROC, 91.6% recall) with a one-pass kernel that trimmed monitoring overhead 6x (4.12% to 0.66%).

`PyTorch` `TransformerLens` `SAE` `FastAPI` `Next.js`

</td>
<td width="50%" valign="top">

**[RAG Eval Sidekick](https://github.com/ana-lan/openai-build-week)**<br>
![OpenAI Build Week](https://img.shields.io/badge/OpenAI-Build_Week-0d1117?style=flat-square&labelColor=818cf8) ![LLM as judge](https://img.shields.io/badge/LLM-as_judge-0d1117?style=flat-square&labelColor=818cf8)<br>
GPT-5.6-powered tool that scores, diagnoses, and auto-tunes RAG pipeline outputs, built with Codex during OpenAI's Build Week hackathon.

`Python` `OpenAI API` `RAG` `LLM-as-Judge`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[DocumentSync AI](https://github.com/ana-lan/DocumentSyncAI-RAG-based-QA-for-Documents)**<br>
![17x throughput](https://img.shields.io/badge/17x-throughput-0d1117?style=flat-square&labelColor=818cf8) ![-38% p95 latency](https://img.shields.io/badge/--38%25-p95_latency-0d1117?style=flat-square&labelColor=818cf8)<br>
RAG Q&A with Qwen2.5-7B self-hosted on vLLM on GKE (NVIDIA L4). Continuous batching scaled throughput 17x, FP8 cut p95 latency 38% with no accuracy loss, and RAGAS evals across 4 chunking strategies lifted context precision 59% and recall 3.6x.

`vLLM` `Kubernetes` `Docker` `GCP` `LangChain` `ChromaDB` `RAGAS`

</td>
<td width="50%" valign="top">

**[Real-Time Crypto Streaming Pipeline](https://github.com/ana-lan/real-time-crypto-data-pipeline)**<br>
![468K records in 72h](https://img.shields.io/badge/468K-records_in_72h-0d1117?style=flat-square&labelColor=818cf8) ![-89% bytes scanned](https://img.shields.io/badge/--89%25-bytes_scanned-0d1117?style=flat-square&labelColor=818cf8)<br>
Streams live market data via Kafka + Spark Structured Streaming into a Redshift star schema, orchestrated with Airflow. Ran 72 hours continuously landing ~468K records, with dead-letter routing and alerts within 5 minutes; cut Athena bytes scanned by 89%.

`Kafka` `Spark` `Airflow` `AWS` `Redshift`

</td>
</tr>
</table>

<br>

## 🧰 Stack

<div align="center">
<img src="https://skillicons.dev/icons?i=python,java,cpp,js,pytorch,tensorflow,sklearn,kafka,aws,gcp,kubernetes,docker,fastapi,nextjs,react,nodejs,postgres,mongodb,redis,linux&theme=dark&perline=10" alt="Core stack"/>
</div>

<br>

**Languages**<br>
![Python](https://img.shields.io/badge/-Python-0d1117?style=flat-square&logo=python&logoColor=818cf8)
![Java](https://img.shields.io/badge/-Java-0d1117?style=flat-square&logo=openjdk&logoColor=818cf8)
![C++](https://img.shields.io/badge/-C++-0d1117?style=flat-square&logo=cplusplus&logoColor=818cf8)
![JavaScript](https://img.shields.io/badge/-JavaScript-0d1117?style=flat-square&logo=javascript&logoColor=818cf8)
![SQL](https://img.shields.io/badge/-SQL-0d1117?style=flat-square&logo=postgresql&logoColor=818cf8)
<br>

**ML / AI**<br>
![PyTorch](https://img.shields.io/badge/-PyTorch-0d1117?style=flat-square&logo=pytorch&logoColor=818cf8)
![TensorFlow](https://img.shields.io/badge/-TensorFlow-0d1117?style=flat-square&logo=tensorflow&logoColor=818cf8)
![Keras](https://img.shields.io/badge/-Keras-0d1117?style=flat-square&logo=keras&logoColor=818cf8)
![Scikit-Learn](https://img.shields.io/badge/-Scikit--Learn-0d1117?style=flat-square&logo=scikitlearn&logoColor=818cf8)
![ONNX Runtime](https://img.shields.io/badge/-ONNX_Runtime-0d1117?style=flat-square&logo=onnx&logoColor=818cf8)
![NumPy](https://img.shields.io/badge/-NumPy-0d1117?style=flat-square&logo=numpy&logoColor=818cf8)
![Pandas](https://img.shields.io/badge/-Pandas-0d1117?style=flat-square&logo=pandas&logoColor=818cf8)
![OpenCV](https://img.shields.io/badge/-OpenCV-0d1117?style=flat-square&logo=opencv&logoColor=818cf8)
![Hugging Face](https://img.shields.io/badge/-Hugging_Face-0d1117?style=flat-square&logo=huggingface&logoColor=818cf8)
![vLLM](https://img.shields.io/badge/-vLLM-0d1117?style=flat-square)
![LangChain](https://img.shields.io/badge/-LangChain-0d1117?style=flat-square)
![RAG](https://img.shields.io/badge/-RAG-0d1117?style=flat-square)
![GenAI](https://img.shields.io/badge/-GenAI-0d1117?style=flat-square)
![LLM](https://img.shields.io/badge/-LLM-0d1117?style=flat-square)
![LLM Evaluation](https://img.shields.io/badge/-LLM_Evaluation-0d1117?style=flat-square)
![Quantization](https://img.shields.io/badge/-Quantization-0d1117?style=flat-square)
![KV Cache](https://img.shields.io/badge/-KV_Cache_Optimization-0d1117?style=flat-square)
![LoRA](https://img.shields.io/badge/-LoRA_/_PEFT-0d1117?style=flat-square)
![Mechanistic Interpretability](https://img.shields.io/badge/-Mechanistic_Interpretability-0d1117?style=flat-square)
![Sparse Autoencoders](https://img.shields.io/badge/-Sparse_Autoencoders-0d1117?style=flat-square)
![TransformerLens](https://img.shields.io/badge/-TransformerLens-0d1117?style=flat-square)
![Sentence Transformers](https://img.shields.io/badge/-Sentence_Transformers-0d1117?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/-Prompt_Engineering-0d1117?style=flat-square)
<br>

**Data Engineering**<br>
![Apache Spark](https://img.shields.io/badge/-Apache_Spark-0d1117?style=flat-square&logo=apachespark&logoColor=818cf8)
![Apache Kafka](https://img.shields.io/badge/-Apache_Kafka-0d1117?style=flat-square&logo=apachekafka&logoColor=818cf8)
![Apache Airflow](https://img.shields.io/badge/-Apache_Airflow-0d1117?style=flat-square&logo=apacheairflow&logoColor=818cf8)
![AWS Glue](https://img.shields.io/badge/-AWS_Glue-0d1117?style=flat-square&logo=amazonaws&logoColor=818cf8)
![AWS Lambda](https://img.shields.io/badge/-AWS_Lambda-0d1117?style=flat-square&logo=awslambda&logoColor=818cf8)
![Hadoop](https://img.shields.io/badge/-Hadoop-0d1117?style=flat-square&logo=apachehadoop&logoColor=818cf8)
![Databricks](https://img.shields.io/badge/-Databricks-0d1117?style=flat-square&logo=databricks&logoColor=818cf8)
![dbt](https://img.shields.io/badge/-dbt-0d1117?style=flat-square&logo=dbt&logoColor=818cf8)
![Hive](https://img.shields.io/badge/-Hive-0d1117?style=flat-square&logo=apachehive&logoColor=818cf8)
![Data Warehousing](https://img.shields.io/badge/-Data_Warehousing_(ETL/ELT)-0d1117?style=flat-square)
<br>

**Backend & Web**<br>
![Node.js](https://img.shields.io/badge/-Node.js-0d1117?style=flat-square&logo=nodedotjs&logoColor=818cf8)
![Express](https://img.shields.io/badge/-Express-0d1117?style=flat-square&logo=express&logoColor=818cf8)
![FastAPI](https://img.shields.io/badge/-FastAPI-0d1117?style=flat-square&logo=fastapi&logoColor=818cf8)
![React](https://img.shields.io/badge/-React-0d1117?style=flat-square&logo=react&logoColor=818cf8)
![Next.js](https://img.shields.io/badge/-Next.js-0d1117?style=flat-square&logo=nextdotjs&logoColor=818cf8)
![HTML5](https://img.shields.io/badge/-HTML5-0d1117?style=flat-square&logo=html5&logoColor=818cf8)
![CSS3](https://img.shields.io/badge/-CSS3-0d1117?style=flat-square&logo=css3&logoColor=818cf8)
![Docker](https://img.shields.io/badge/-Docker-0d1117?style=flat-square&logo=docker&logoColor=818cf8)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-0d1117?style=flat-square&logo=kubernetes&logoColor=818cf8)
![Redis](https://img.shields.io/badge/-Redis-0d1117?style=flat-square&logo=redis&logoColor=818cf8)
![Postman](https://img.shields.io/badge/-Postman-0d1117?style=flat-square&logo=postman&logoColor=818cf8)
![JWT](https://img.shields.io/badge/-JWT_Auth-0d1117?style=flat-square&logo=jsonwebtokens&logoColor=818cf8)
![REST APIs](https://img.shields.io/badge/-REST_APIs-0d1117?style=flat-square)
![Microservices](https://img.shields.io/badge/-Microservices-0d1117?style=flat-square)
![System Design](https://img.shields.io/badge/-System_Design-0d1117?style=flat-square)
![Distributed Systems](https://img.shields.io/badge/-Distributed_Systems-0d1117?style=flat-square)
![CI/CD](https://img.shields.io/badge/-CI/CD-0d1117?style=flat-square)
![Vercel](https://img.shields.io/badge/-Vercel-0d1117?style=flat-square&logo=vercel&logoColor=818cf8)
![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-0d1117?style=flat-square&logo=githubactions&logoColor=818cf8)
![OOP](https://img.shields.io/badge/-OOP-0d1117?style=flat-square)
<br>

**Cloud & Databases**<br>
![AWS](https://img.shields.io/badge/-AWS-0d1117?style=flat-square&logo=amazonaws&logoColor=818cf8)
![Amazon S3](https://img.shields.io/badge/-Amazon_S3-0d1117?style=flat-square&logo=amazons3&logoColor=818cf8)
![Amazon EC2](https://img.shields.io/badge/-Amazon_EC2-0d1117?style=flat-square&logo=amazonec2&logoColor=818cf8)
![Redshift](https://img.shields.io/badge/-Redshift-0d1117?style=flat-square&logo=amazonaws&logoColor=818cf8)
![Athena](https://img.shields.io/badge/-Athena-0d1117?style=flat-square&logo=amazonaws&logoColor=818cf8)
![QuickSight](https://img.shields.io/badge/-QuickSight-0d1117?style=flat-square&logo=amazonaws&logoColor=818cf8)
![CloudWatch](https://img.shields.io/badge/-CloudWatch-0d1117?style=flat-square&logo=amazoncloudwatch&logoColor=818cf8)
![GCP](https://img.shields.io/badge/-GCP_(GKE)-0d1117?style=flat-square&logo=googlecloud&logoColor=818cf8)
![MySQL](https://img.shields.io/badge/-MySQL-0d1117?style=flat-square&logo=mysql&logoColor=818cf8)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-0d1117?style=flat-square&logo=postgresql&logoColor=818cf8)
![MongoDB](https://img.shields.io/badge/-MongoDB-0d1117?style=flat-square&logo=mongodb&logoColor=818cf8)
![ChromaDB](https://img.shields.io/badge/-ChromaDB-0d1117?style=flat-square)
![DuckDB](https://img.shields.io/badge/-DuckDB-0d1117?style=flat-square&logo=duckdb&logoColor=818cf8)
<br>

**Analytics & Visualization**<br>
![EDA](https://img.shields.io/badge/-EDA-0d1117?style=flat-square)
![Data Visualization](https://img.shields.io/badge/-Data_Visualization-0d1117?style=flat-square)
![Tableau](https://img.shields.io/badge/-Tableau-0d1117?style=flat-square&logo=tableau&logoColor=818cf8)
![Power BI](https://img.shields.io/badge/-Power_BI-0d1117?style=flat-square&logo=powerbi&logoColor=818cf8)
![Streamlit](https://img.shields.io/badge/-Streamlit-0d1117?style=flat-square&logo=streamlit&logoColor=818cf8)
<br>

**Tools & Robotics**<br>
![Git](https://img.shields.io/badge/-Git-0d1117?style=flat-square&logo=git&logoColor=818cf8)
![GitHub](https://img.shields.io/badge/-GitHub-0d1117?style=flat-square&logo=github&logoColor=818cf8)
![Linux](https://img.shields.io/badge/-Linux-0d1117?style=flat-square&logo=linux&logoColor=818cf8)
![ROS](https://img.shields.io/badge/-ROS-0d1117?style=flat-square)
![CMake](https://img.shields.io/badge/-CMake-0d1117?style=flat-square&logo=cmake&logoColor=818cf8)
![pytest](https://img.shields.io/badge/-pytest-0d1117?style=flat-square&logo=pytest&logoColor=818cf8)
<br>

<br>

<br>

## 📊 GitHub

<div align="center">

<img src="./profile/stats.svg" height="180"/>
<img src="./profile/top-langs.svg" height="180"/>

<img src="https://streak-stats.demolab.com/?user=ana-lan&hide_border=true&background=0d1117&ring=818cf8&fire=818cf8&currStreakLabel=818cf8&sideLabels=8b949e&sideNums=8b949e&dates=484f58&currStreakNum=e6edf3&sideAreaColor=0d1117&border=30363d"/>

<img src="https://raw.githubusercontent.com/ana-lan/ana-lan/output/github-contribution-grid-snake-dark.svg" alt="Snake animation" width="100%"/>

</div>
