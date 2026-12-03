# Awesome Artificial Intelligence (AI) Research [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated meta-list of AI research paper lists, surveys, benchmarks, model hubs, and learning resources. It prioritizes active, high-signal, or historically useful resources for researchers and beginners.

## Contents

* [Foundation Models, LLMs, and Agents](#foundation-models-llms-and-agents)
  * [Large Language Models](#large-language-models)
  * [Long-Context LLMs](#long-context-llms)
  * [Reasoning, Post-Training, and Synthetic Data](#reasoning-post-training-and-synthetic-data)
  * [RAG, Search, and Knowledge-Intensive AI](#rag-search-and-knowledge-intensive-ai)
  * [AI Agents](#ai-agents)
  * [Agent Protocols, Memory, and Tooling](#agent-protocols-memory-and-tooling)
  * [Alignment, Safety, Security, and Trustworthiness](#alignment-safety-security-and-trustworthiness)
  * [Efficient LLMs and Systems](#efficient-llms-and-systems)
* [Multimodal, Vision-Language, and Generative AI](#multimodal-vision-language-and-generative-ai)
  * [Multimodal and Vision-Language Models](#multimodal-and-vision-language-models)
  * [Diffusion and Generative Models](#diffusion-and-generative-models)
  * [Computer Vision](#computer-vision)
  * [Embodied AI, Robotics, and World Models](#embodied-ai-robotics-and-world-models)
* [Core Machine Learning Research](#core-machine-learning-research)
  * [General ML, Surveys, and Methods](#general-ml-surveys-and-methods)
  * [Data-Centric AI and Data Curation](#data-centric-ai-and-data-curation)
  * [Robustness, Interpretability, and Learning Paradigms](#robustness-interpretability-and-learning-paradigms)
  * [Reinforcement Learning](#reinforcement-learning)
  * [Federated and Privacy-Preserving ML](#federated-and-privacy-preserving-ml)
  * [Graph Learning and Knowledge Graphs](#graph-learning-and-knowledge-graphs)
* [Domain Applications](#domain-applications)
  * [Natural Language, Speech, and Audio](#natural-language-speech-and-audio)
  * [Recommendation, Search, and Ads](#recommendation-search-and-ads)
  * [Science, Medicine, and Quant](#science-medicine-and-quant)
  * [Anomaly Detection](#anomaly-detection)
* [Research Feeds, Benchmarks, and Model/Data Hubs](#research-feeds-benchmarks-and-modeldata-hubs)
  * [Paper Discovery and Code](#paper-discovery-and-code)
  * [Models, Datasets, and Evaluation](#models-datasets-and-evaluation)
  * [Learning Paths](#learning-paths)

## Foundation Models, LLMs, and Agents

### Large Language Models

* [Awesome LLM](https://github.com/Hannibal046/Awesome-LLM) - broad LLM papers, model lists, training, inference, evaluation, and tutorials.
* [Awesome LLM Reasoning](https://github.com/atfortes/Awesome-LLM-Reasoning) - reasoning, chain-of-thought, o1/R1-style methods, and multimodal reasoning.
* [Awesome Reasoning Foundation Models](https://github.com/reasoning-survey/Awesome-Reasoning-Foundation-Models) - reasoning with language, vision, and multimodal foundation models.
* [Awesome LLM Evaluation Papers](https://github.com/tjunlp-lab/Awesome-LLMs-Evaluation-Papers) - evaluation methods, benchmarks, and survey papers.
* [Awesome Multilingual LLMs Papers](https://github.com/tjunlp-lab/Awesome-Multilingual-LLMs-Papers) - multilingual LLM data, training, evaluation, and applications.

### Long-Context LLMs

* [Thus Spake Long-Context LLM](https://github.com/OpenMOSS/Thus-Spake-Long-Context-LLM) - survey and paper list covering long-context architecture, infrastructure, training, inference, and evaluation.
* [RULER](https://github.com/NVIDIA/RULER) - synthetic benchmark for evaluating effective long-context language model performance across configurable tasks and sequence lengths.

### Reasoning, Post-Training, and Synthetic Data

* [Awesome Inference-Time Scaling](https://github.com/ThreeSR/Awesome-Inference-Time-Scaling) - inference/test-time compute, search, self-refinement, and verifier-guided reasoning papers.
* [Awesome Test-Time Scaling in LLMs](https://github.com/testtimescaling/testtimescaling.github.io) - survey-oriented taxonomy and paper list for test-time scaling.
* [Awesome LLM Post-Training](https://github.com/mbzuai-oryx/Awesome-LLM-Post-training) - reasoning LLM post-training, RL, distillation, alignment, and evaluation resources.
* [TRL](https://github.com/huggingface/trl) - Hugging Face library for SFT, DPO, GRPO, reward modeling, and RLHF post-training.
* [verl](https://github.com/verl-project/verl) - flexible RL post-training framework for LLMs with scalable rollout and training infrastructure.
* [Open R1](https://github.com/huggingface/open-r1) - open reproduction project for DeepSeek-R1 training, evaluation, and synthetic reasoning data.
* [Awesome LLM Synthetic Data](https://github.com/wasiahmad/Awesome-LLM-Synthetic-Data) - synthetic data generation papers, tools, and guides for LLM training and post-training.

### RAG, Search, and Knowledge-Intensive AI

* [Awesome RAG](https://github.com/coree/awesome-rag) - retrieval-augmented generation papers, tutorials, tools, and workshops.
* [FlashRAG](https://github.com/RUC-NLPIR/FlashRAG) - research toolkit for efficient RAG pipelines, datasets, metrics, and reproducible experiments.
* [Awesome LLM KG](https://github.com/RManLuo/Awesome-LLM-KG) - unifying LLMs and knowledge graphs.
* [Database Learning](https://github.com/pingcap/awesome-database-learning) - database systems, data management, and ML-related database resources.

### AI Agents

* [Awesome AI Agents](https://github.com/e2b-dev/awesome-ai-agents) - autonomous agent projects and resources.
* [Awesome AI Agent Papers](https://github.com/VoltAgent/awesome-ai-agent-papers) - weekly updated 2026 agent research papers on memory, tools, evaluation, workflows, and security.
* [Awesome LLM Agent Evaluation](https://github.com/vnageshwaran-de/Awesome-LLM-Agent-Evaluation) - living survey companion and benchmark corpus for LLM-agent evaluation.
* [Awesome Code Agents](https://github.com/euniai/awesome-code-agents) - coding agents, software engineering agents, benchmarks, and research papers.
* [Awesome GUI Agent](https://github.com/showlab/awesome-gui-agent) - papers and resources for multimodal GUI, browser, and computer-use agents.
* [Awesome Computer Use](https://github.com/ranpox/awesome-computer-use) - computer-use GUI agent papers, projects, blogs, and benchmarks.
* [Awesome Data Agents](https://github.com/HKUSTDial/awesome-data-agents) - agents for data preparation, analysis, and data management.
* [Awesome Agents for Science](https://github.com/OSU-NLP-Group/awesome-agents4science) - LLM agents for scientific research and development.
* [Awesome Edge AI for Multimodal Agents](https://github.com/yh-yao/awesome-edge-ai-agents) - efficient multimodal agents on mobile and edge devices.
* [Open Deep Research](https://github.com/langchain-ai/open_deep_research) - open-source research agent implementation for iterative search, synthesis, and reporting.

### Agent Protocols, Memory, and Tooling

* [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - large curated list of Model Context Protocol servers for connecting agents to tools and data sources.
* [Awesome MCP Clients](https://github.com/punkpeye/awesome-mcp-clients) - MCP-capable clients and applications across desktop, IDE, CLI, and agent workflows.
* [MCP Agent](https://github.com/lastmile-ai/mcp-agent) - framework and patterns for building agents on top of Model Context Protocol.
* [Awesome Agent Memory](https://github.com/TeleAI-UAGI/Awesome-Agent-Memory) - papers, systems, and benchmarks for long-term memory, context engineering, retrieval, and reasoning in agents.

### Alignment, Safety, Security, and Trustworthiness

* [Awesome LLM Safety Papers](https://github.com/tjunlp-lab/Awesome-LLM-Safety-Papers) - LLM safety, alignment, jailbreaks, privacy, and robustness papers.
* [AgentHarm](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c493d23af93118975cdbc32cbe7323f5-Abstract-Conference.html) - benchmark for harmful multi-step LLM agent tasks and jailbreak robustness.
* [Awesome AI Safety](https://github.com/Giskard-AI/awesome-ai-safety) - AI quality, testing, robustness, fairness, and privacy.
* [Awesome AI Alignment](https://github.com/dit7ya/awesome-ai-alignment) - alignment research resources and reading paths.
* [Awesome AI Security](https://github.com/DeepSpaceHarbor/Awesome-AI-Security) - adversarial ML, LLM security, and broader AI security.
* [Machine Learning for Cyber Security](https://github.com/jivoi/awesome-ml-for-cybersecurity) - ML methods for cyber security.
* [Threat Detection and Hunting](https://github.com/0x4D31/awesome-threat-detection#research-papers) - practical security detection and hunting research resources.

### Efficient LLMs and Systems

* [Awesome Efficient LLM](https://github.com/horseee/Awesome-Efficient-LLM) - quantization, pruning, KV cache compression, MoE, serving, and efficient reasoning.
* [Awesome Resource-Efficient LLM Papers](https://github.com/tiingweii-shii/Awesome-Resource-Efficient-LLM-Papers) - resource-efficient LLM pre-training, fine-tuning, and inference.
* [Awesome LLMOps](https://github.com/awesomelistsio/awesome-llmops) - production LLM lifecycle, evaluation, observability, deployment, and prompt management.
* [Model Inference Deployment](https://github.com/Yulv-git/Model-Inference-Deployment) - inference deployment frameworks across TensorRT, ONNX Runtime, OpenVINO, TVM, mobile runtimes, and edge accelerators.

## Multimodal, Vision-Language, and Generative AI

### Multimodal and Vision-Language Models

* [Awesome Multimodal Modeling](https://github.com/OpenEnvision-Lab/Awesome-Multimodal-Modeling) - unified multimodal modeling across MLLMs, understanding, generation, and omni-modal agents.
* [Awesome Multimodal Large Language Models](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models) - current MLLM papers, benchmarks, datasets, and evaluation.
* [Awesome Large Multimodal Models](https://github.com/FudanDISC/Awesome-Large-Multimodal-Models) - large multimodal models from input-output space perspectives.
* [Awesome Large Vision-Language Model](https://github.com/SuperBruceJia/Awesome-Large-Vision-Language-Model) - VLM papers, medical foundation models, benchmarks, and presentations.
* [Awesome Vision-Language Models for Vision Tasks](https://github.com/jingyi0000/VLM_survey) - VLMs for classification, detection, segmentation, and other vision tasks.
* [Awesome Multimodal Reasoning](https://github.com/The-Martyr/Awesome-Multimodal-Reasoning) - multimodal reasoning and RL-based visual reasoning papers, surveys, benchmarks, and datasets.
* [Awesome Multimodal Foundation Model Evaluations](https://github.com/yuanyehome/Awesome-Multimodal-Evaluation-Papers) - survey companion and paper list for evaluating multimodal foundation models.
* [Awesome Document Understanding](https://github.com/harrytea/Awesome-Document-Understanding) - document AI, OCR, layout understanding, and document-oriented MLLM resources.
* [Awesome Multimodal ML](https://github.com/pliang279/awesome-multimodal-ml) - classic and modern multimodal machine learning resources.
* [MMLongBench](https://github.com/EdinburghNLP/MMLongBench) - benchmark and evaluation code for long-context vision-language models.
* [Video-MME-v2](https://github.com/MME-Benchmarks/Video-MME-v2) - benchmark and evaluation pipeline for comprehensive video understanding in multimodal models.
* [ZeroBench](https://zerobench.github.io/) - challenging visual reasoning benchmark, dataset, and leaderboard for large multimodal models.
* [WorldBench](https://github.com/zlab-princeton/WorldBench) - visually diverse multimodal reasoning benchmark with evaluation code for large multimodal models.
* [MMMU](https://github.com/MMMU-Benchmark/MMMU) - multidisciplinary multimodal understanding and reasoning benchmark with evaluation code and leaderboard.
* [MathVista](https://github.com/lupantech/MathVista) - benchmark, dataset, and leaderboard for mathematical reasoning in visual contexts.

### Diffusion and Generative Models

* [Awesome Diffusion Models](https://github.com/diff-usion/Awesome-Diffusion-Models) - diffusion and score-based generative model papers and resources.
* [Awesome Video World Models](https://github.com/hit-perfect/Awesome-Video-World-Models) - video generation and interactive world-model papers with a state/dynamics taxonomy.
* [Awesome Video Diffusions](https://github.com/longxiang-ai/awesome-video-diffusions) - auto-updated video diffusion and video generation paper tracker.
* [Really Awesome GAN](https://github.com/nightrome/really-awesome-gan#papers) - GAN papers and resources.
* [Awesome Normalizing Flows](https://github.com/janosh/awesome-normalizing-flows) - normalizing flow papers and implementations.

### Computer Vision

* [Awesome Deep Vision](https://github.com/kjw0612/awesome-deep-vision) - classic deep vision resources with high historical value.
* [Awesome Object Detection](https://github.com/amusi/awesome-object-detection) - object detection papers.
* [Deep Learning Object Detection](https://github.com/hoya012/deep_learning_object_detection) - object detection paper list with many classic references.
* [3D Gaussian Splatting Papers](https://github.com/Awesome3DGS/3D-Gaussian-Splatting-Papers) - actively maintained 3D Gaussian Splatting paper tracker, including conference-specific lists.
* [Awesome Lane Detection](https://github.com/amusi/awesome-lane-detection) - lane detection papers.
* [Awesome Visual Transformer](https://github.com/dk-liang/Awesome-Visual-Transformer) - transformers for computer vision.
* [Awesome Point Cloud Analysis](https://github.com/NUAAXQ/awesome-point-cloud-analysis-2021) - 3D point cloud papers and datasets.
* [3D Point Cloud](https://github.com/zhulf0804/3D-PointCloud) - point cloud deep learning resources.
* [Awesome Crowd Counting](https://github.com/gjy3035/Awesome-Crowd-Counting) - crowd counting papers and datasets.
* [Awesome Face Recognition](https://github.com/ChanChiChoi/awesome-Face_Recognition) - face detection, recognition, alignment, generation, and anti-spoofing.
* [Awesome Image Classification](https://github.com/weiaicunzai/awesome-image-classification) - image classification papers and code.
* [Awesome CBIR Papers](https://github.com/willard-yuan/awesome-cbir-papers) - image retrieval and content-based image retrieval.

### Embodied AI, Robotics, and World Models

* [Awesome Embodied AI](https://github.com/wadeKeith/Awesome-Embodied-AI) - embodied AI surveys, VLA models, datasets, simulators, humanoids, and safety.
* [Awesome Physical AI](https://github.com/keon/awesome-physical-ai) - VLA models, robot foundation models, world models, diffusion policies, evaluation, and safety.
* [Awesome Embodied AI (BotsTest)](https://github.com/fendouai/awesome-embodied-ai) - robot hardware, simulation tools, models, datasets, and benchmarks in English and Chinese.
* [Awesome VLA Robotics](https://github.com/Jiaaqiliu/Awesome-VLA-Robotics) - vision-language-action models and robot foundation model papers.
* [Awesome VLA Papers](https://github.com/hanjianhua44/Awesome-VLA-Papers) - VLA papers covering robotics, autonomous driving, world models, and spatial reasoning.
* [Awesome World Models](https://github.com/leofan90/Awesome-World-Models) - world models for video generation, embodied AI, robotics, and autonomous driving.
* [Awesome World Models for Robots](https://github.com/operator22th/awesome-world-models-for-robots) - world-model papers, datasets, and workshops focused on robotics.
* [Awesome Autonomous Vehicles](https://github.com/manfreddiaz/awesome-autonomous-vehicles#papers) - self-driving and autonomous vehicle resources.

## Core Machine Learning Research

### General ML, Surveys, and Methods

* [Machine Learning Surveys](https://github.com/eugeneyan/ml-surveys) - survey papers across ML, NLP, CV, graphs, RL, and recommendation.
* [Machine Learning Surveys and Tutorials](https://github.com/metrofun/machine-learning-surveys) - older but still useful survey collection.
* [AutoML Papers](https://github.com/hibayesian/awesome-automl-papers) - automated machine learning papers and tutorials.
* [Awesome AutoDL](https://github.com/D-X-Y/Awesome-AutoDL) - automated deep learning and neural architecture search.
* [Awesome Architecture Search](https://github.com/markdtw/awesome-architecture-search) - neural architecture search resources.
* [Awesome Causality Algorithms](https://github.com/rguo12/awesome-causality-algorithms) - causal discovery and inference algorithms.
* [Awesome Decision Tree Papers](https://github.com/benedekrozemberczki/awesome-decision-tree-papers) - decision tree, classification tree, and regression tree papers.
* [Bayesian Deep Learning Survey](https://github.com/js05212/BayesianDeepLearning-Survey) - Bayesian deep learning survey resources.
* [Deep Learning Uncertainty](https://github.com/ahmedmalaa/deep-learning-uncertainty) - predictive uncertainty in deep learning.
* [Awesome Online Machine Learning](https://github.com/MaxHalford/awesome-online-machine-learning) - online and streaming ML resources.
* [Awesome Time Series Papers](https://github.com/TSCenter/awesome-time-series-papers) - recent time-series papers and code across forecasting, anomaly detection, foundation models, and representation learning.

### Data-Centric AI and Data Curation

* [Awesome Open Data-Centric AI](https://github.com/Renumics/awesome-open-data-centric-ai) - open-source tools for data-centric AI on unstructured data.
* [Data-Juicer](https://github.com/datajuicer/data-juicer) - data processing, cleaning, filtering, and analysis toolkit for foundation-model datasets.
* [Awesome Synthetic Datasets](https://github.com/davanstrien/awesome-synthetic-datasets) - practical resources and examples for creating synthetic text and vision datasets.

### Robustness, Interpretability, and Learning Paradigms

* [Adversarial Machine Learning](https://github.com/wangjksjtu/awesome-AML) - adversarial ML papers and resources.
* [Awesome Machine Learning Interpretability](https://github.com/jphall663/awesome-machine-learning-interpretability#review-and-general-papers) - responsible ML, interpretability, and explainability.
* [Awesome LLM Interpretability](https://github.com/JShollaj/awesome-llm-interpretability) - LLM interpretability tools, papers, communities, sparse autoencoders, probing, and mechanistic interpretability resources.
* [Awesome Interpretable Machine Learning](https://github.com/lopusz/awesome-interpretable-machine-learning) - interpretable ML papers.
* [Awesome Explainable AI](https://github.com/wangyongjie-ntu/Awesome-explainable-AI) - explainability papers and resources.
* [Awesome Knowledge Distillation](https://github.com/dkozlov/awesome-knowledge-distillation) - distillation papers and implementations.
* [Awesome Self-Supervised Learning](https://github.com/jason718/awesome-self-supervised-learning) - self-supervised learning methods.
* [Awesome Learning with Label Noise](https://github.com/subeeshvasu/Awesome-Learning-with-Label-Noise) - noisy-label learning papers.
* [Awesome Meta Learning](https://github.com/sudharsan13296/Awesome-Meta-Learning) - meta-learning papers and resources.
* [Awesome Transfer Learning](https://github.com/artix41/awesome-transfer-learning) - transfer learning and domain adaptation.
* [Awesome Domain Adaptation](https://github.com/zhaoxin94/awesome-domain-adaptation) - domain adaptation papers and code.
* [Awesome Open World Learning](https://github.com/zhoudw-zdw/Awesome-open-world-learning) - open-world, open-set, and incremental recognition.
* [Awesome Incremental Learning](https://github.com/xialeiliu/Awesome-Incremental-Learning) - incremental and lifelong learning.
* [Continual Learning Papers](https://github.com/optimass/continual_learning_papers) - continual learning papers.

### Reinforcement Learning

* [Awesome RL](https://github.com/aikorea/awesome-rl) - reinforcement learning resources.
* [Awesome Deep RL](https://github.com/tigerneil/awesome-deep-rl) - deep reinforcement learning papers.
* [Deep Reasoning Papers](https://github.com/floodsung/Deep-Reasoning-Papers) - neural-symbolic, logical, visual, and planning-oriented reasoning.

### Federated and Privacy-Preserving ML

* [Awesome Federated Learning](https://github.com/weimingwill/awesome-federated-learning) - federated learning papers and resources.
* [Awesome Federated Machine Learning](https://github.com/innovation-cat/Awesome-Federated-Machine-Learning) - federated ML papers, books, code, tutorials, and videos.

### Graph Learning and Knowledge Graphs

* [Graph-Based Deep Learning Literature](https://github.com/naganandy/graph-based-deep-learning-literature) - graph deep learning papers by venue.
* [Awesome Graph Neural Networks](https://github.com/nnzhan/Awesome-Graph-Neural-Networks) - GNN paper list.
* [Must-Read Papers on GNN](https://github.com/thunlp/GNNPapers) - curated GNN papers.
* [Awesome Self-Supervised GNN](https://github.com/ChandlerBang/awesome-self-supervised-gnn) - self-supervised learning on graphs.
* [Awesome Graph Classification](https://github.com/benedekrozemberczki/awesome-graph-classification) - graph classification and representation learning.
* [Awesome Community Detection](https://github.com/benedekrozemberczki/awesome-community-detection) - community detection papers.
* [Knowledge Graphs](https://github.com/shaoxiongji/knowledge-graphs) - knowledge graph papers and resources.
* [Knowledge Representation Learning](https://github.com/thunlp/KRLPapers) - knowledge representation learning papers.

## Domain Applications

### Natural Language, Speech, and Audio

* [Awesome NLG](https://github.com/tokenmill/awesome-nlg) - natural language generation papers and resources.
* [Awesome Sentence Embedding](https://github.com/Separius/awesome-sentence-embedding) - sentence embedding resources.
* [Awesome Large Speech Model](https://github.com/huangcanan/Awesome-Large-Speech-Model) - large speech/audio model papers, datasets, tools, applications, and benchmarks.
* [Awesome Speech Recognition and Speech Synthesis Papers](https://github.com/zzw922cn/awesome-speech-recognition-speech-synthesis-papers) - ASR and TTS papers.
* [Awesome Speech Enhancement](https://github.com/nanahou/Awesome-Speech-Enhancement) - speech enhancement papers and tutorials.
* [Speech Synthesis Papers](https://github.com/xcmyz/speech-synthesis-paper) - speech synthesis paper list.
* [Awesome Deep Learning Music](https://github.com/ybayle/awesome-deep-learning-music) - deep learning for music.

### Recommendation, Search, and Ads

* [RSTutorials](https://github.com/hongleizhang/RSPapers) - must-read recommender system papers.
* [Awesome Recommender System](https://github.com/scnu-dil/awesome-RecSys) - recommender system papers.
* [Awesome Deep Learning Papers for Search, Recommendation, and Advertising](https://github.com/guyulongcs/Awesome-Deep-Learning-Papers-for-Search-Recommendation-Advertising) - industrial search, recommendation, ranking, ads, LLM, and RL papers.
* [Real-Time Bidding Papers](https://github.com/wnzhang/rtb-papers) - RTB and computational advertising papers.

### Science, Medicine, and Quant

* [Awesome AI for Science](https://github.com/ai-boost/awesome-ai-for-science) - AI tools, papers, datasets, and frameworks for scientific discovery.
* [Awesome Scientific Language Models](https://github.com/yuzhimanhua/Awesome-Scientific-Language-Models) - scientific language models across math, physics, chemistry, materials, biology, medicine, and geoscience.
* [Awesome AI for Research](https://github.com/THU-KEG/Awesome-AI-for-Research) - AI-for-research papers and systems organized by research stage, role, domain, and evaluation.
* [Awesome Deep Research Agent](https://github.com/ai-agents-2030/awesome-deep-research-agent) - deep research agents, AI scientist systems, search-augmented reasoning, and research workflow papers.
* [Awesome AI Scientist](https://github.com/ResearAI/Awesome-AI-Scientist) - survey-style collection on AI scientists, AI researchers, AI engineers, and automated research pipelines.
* [SciAgentArena](https://sciagentarena.github.io/) - living benchmark for evaluating AI agents on real-world scientific research tasks across domains.
* [ScienceAgentBench](https://github.com/OSU-NLP-Group/ScienceAgentBench) - benchmark and evaluation harness for language agents on data-driven scientific discovery tasks.
* [Terminal-Bench-Science](https://github.com/harbor-framework/terminal-bench-science) - terminal-agent benchmark for expert-curated scientific research workflows across domains.
* [AIRS-Bench](https://github.com/facebookresearch/airs-bench) - benchmark and evaluation code for AI research science agents on tasks from machine learning papers.
* [FrontierScience](https://openai.com/index/frontierscience/) - expert-level scientific reasoning benchmark across physics, chemistry, and biology.
* [Awesome DeepBio](https://github.com/gokceneraslan/awesome-deepbio) - deep learning for computational biology.
* [Helical](https://github.com/helicalAI/helical) - framework for using and fine-tuning bio foundation models across genomics and transcriptomics.
* [ChemBench](https://github.com/lamalab-org/chembench) - benchmark suite and evaluation package for chemistry-focused language and multimodal models.
* [Awesome GAN for Medical Imaging](https://github.com/xinario/awesome-gan-for-medical-imaging) - medical image synthesis papers.
* [Awesome AI Agents for Healthcare](https://github.com/AgenticHealthAI/Awesome-AI-Agents-for-Healthcare) - healthcare agentic AI papers and resources.
* [HealthBench](https://openai.com/index/healthbench/) - benchmark for evaluating AI systems on realistic health conversations with physician-written rubrics.
* [Awesome Quant Machine Learning Trading](https://github.com/grananqvist/Awesome-Quant-Machine-Learning-Trading) - quant trading and ML resources.

### Anomaly Detection

* [Anomaly Detection Resources](https://github.com/yzhao062/anomaly-detection-resources#4-papers) - anomaly detection papers, books, code, and datasets.
* [Awesome Anomaly Detection](https://github.com/hoya012/awesome-anomaly-detection) - anomaly detection papers and resources.

## Research Feeds, Benchmarks, and Model/Data Hubs

### Paper Discovery and Code

* [Papers with Code](https://paperswithcode.com/) - papers, tasks, datasets, code, and leaderboards.
* [Hugging Face Papers](https://huggingface.co/papers) - daily ML paper discovery and discussion.
* [arXiv Sanity](https://arxiv-sanity-lite.com/) - arXiv search and paper recommendation.
* [Semantic Scholar](https://www.semanticscholar.org/) - AI-powered academic search.
* [OpenReview](https://openreview.net/) - conference submissions, reviews, and accepted papers.

### Models, Datasets, and Evaluation

* [Hugging Face Models](https://huggingface.co/models) - model hub for open models.
* [Hugging Face Datasets](https://huggingface.co/datasets) - dataset hub for ML research.
* [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) - open model evaluation leaderboard.
* [LMArena Leaderboard](https://lmarena.ai/leaderboard) - human-preference leaderboard for chat and multimodal models.
* [LiveBench](https://livebench.ai/) - contamination-resistant LLM benchmark with refreshed objective tasks and a public leaderboard.
* [Epoch AI Benchmarks](https://epoch.ai/benchmarks) - benchmark results hub for tracking frontier model capabilities across major evaluation suites.
* [Artificial Analysis](https://artificialanalysis.ai/) - independent benchmark hub for language, multimodal, speech, agent, provider, and hardware comparisons.
* [Awesome AI Benchmarks](https://github.com/panilya/awesome-ai-benchmarks) - searchable collection of benchmarks for agents, reasoning, code, multimodal, translation, and other AI domains.
* [Awesome LLM Eval](https://github.com/onejune2018/awesome-llm-eval) - tools, datasets, benchmarks, leaderboards, papers, and demos for LLM evaluation.
* [Awesome Scientific LLM Benchmarks](https://github.com/subinium/Awesome-Scientific-LLM-Benchmarks) - benchmarks for evaluating LLMs on scientific reasoning, discovery, and domain knowledge.
* [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) - widely used framework for evaluating language models on many benchmark tasks.
* [OpenAI Evals](https://github.com/openai/evals) - framework and open registry for evaluating LLMs and LLM systems.
* [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) - open-source framework for LLM, multimodal, coding, and agent evaluations.
* [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals) - community collection of ready-to-run benchmark implementations for Inspect AI.
* [OpenCompass](https://github.com/open-compass/opencompass) - open evaluation platform for LLMs and multimodal models.
* [VLMEvalKit](https://github.com/open-compass/VLMEvalKit) - open-source toolkit for evaluating large vision-language models across many multimodal benchmarks.
* [HELM](https://github.com/stanford-crfm/helm) - holistic evaluation framework and leaderboards for language, multimodal, safety, and domain benchmarks.
* [HAL](https://hal.cs.princeton.edu/) - standardized cost-aware leaderboard and harness for reproducible AI agent evaluation.
* [GAIA](https://huggingface.co/gaia-benchmark) - benchmark and leaderboard for tool-using, multimodal, web-browsing AI assistants.
* [BrowseComp](https://openai.com/index/browsecomp/) - benchmark for browsing agents that must locate hard-to-find information on the web.
* [AgentBench](https://github.com/THUDM/AgentBench) - benchmark and leaderboard for evaluating LLM agents across interactive environments.
* [ARC-AGI](https://github.com/fchollet/ARC-AGI) - abstraction-and-reasoning benchmark for testing generalization on novel visual puzzle tasks.
* [WebArena](https://github.com/web-arena-x/webarena) - realistic self-hosted web environment and benchmark for autonomous web agents.
* [BrowserGym](https://github.com/ServiceNow/BrowserGym) - extensible Gym environment for web-agent research with packaged browser automation benchmarks.
* [OSWorld](https://github.com/xlang-ai/OSWorld) - benchmark for multimodal agents completing open-ended tasks in real computer environments.
* [AndroidWorld](https://github.com/google-research/android_world) - environment and benchmark for autonomous agents operating Android apps through an emulator.
* [tau2-bench](https://github.com/sierra-research/tau2-bench) - tool-agent-user interaction benchmark for text and voice customer-service agents.
* [The Agent Company](https://github.com/TheAgentCompany/TheAgentCompany) - benchmark for autonomous agents completing workplace tasks in a simulated software company.
* [AutomationBench](https://github.com/zapier/AutomationBench) - benchmark for evaluating AI agents on realistic business workflows across simulated SaaS tools.
* [Berkeley Function Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard) - leaderboard and evaluation suite for LLM tool-use and function-calling capabilities.
* [Humanity's Last Exam](https://lastexam.ai/) - expert-level benchmark designed to test frontier models across broad academic subjects.
* [FrontierMath](https://epoch.ai/frontiermath/tiers-1-4/about) - advanced mathematical reasoning benchmark and leaderboard for evaluating frontier AI systems.
* [SWE-bench](https://github.com/SWE-bench/SWE-bench) - benchmark and evaluation harness for real-world software engineering issue resolution.
* [SWE-bench Multimodal](https://www.swebench.com/multimodal.html) - benchmark for software engineering agents on real-world issues with visual elements.
* [SWE-bench Pro](https://github.com/scaleapi/SWE-bench_Pro-os) - long-horizon software engineering benchmark for agents on larger production codebases.
* [SWE-Lancer](https://github.com/openai/frontier-evals/tree/main/project/swelancer) - benchmark of real freelance software engineering tasks with end-to-end tests and managerial decisions.
* [LiveCodeBench](https://github.com/LiveCodeBench/LiveCodeBench) - contamination-aware benchmark for code generation, repair, execution, and test prediction.
* [BigCodeBench](https://github.com/bigcode-project/bigcodebench) - practical code-generation benchmark with diverse function calls, complex instructions, and a leaderboard.
* [Terminal-Bench](https://www.tbench.ai/) - realistic terminal-agent benchmark suite spanning software engineering, ML, security, and data tasks.
* [PaperBench](https://github.com/openai/frontier-evals/tree/main/project/paperbench) - benchmark for end-to-end replication of state-of-the-art AI papers.
* [MLE-bench](https://github.com/openai/mle-bench) - benchmark for measuring how well AI agents perform at machine learning engineering.
* [RE-Bench](https://github.com/METR/RE-Bench) - benchmark for evaluating AI agents on frontier AI research and development tasks against human experts.
* [MLGym](https://github.com/facebookresearch/MLGym) - framework and benchmark for evaluating AI research agents on open-ended machine learning tasks.
* [SciCode](https://github.com/scicode-bench/SciCode) - scientist-curated benchmark for code generation on realistic scientific research problems.
* [AstaBench](https://allenai.org/asta/bench) - benchmark suite and leaderboards for evaluating agents on scientific research tasks.
* [MTEB](https://github.com/embeddings-benchmark/mteb) - embedding benchmark suite and leaderboard across languages, tasks, and modalities.
* [Simple Evals](https://github.com/openai/simple-evals) - lightweight evaluation examples and baseline eval implementations.
* [DeepEval](https://github.com/confident-ai/deepeval) - LLM evaluation framework for unit-style tests, RAG metrics, agents, and CI workflows.
* [Awesome Public Datasets](https://github.com/awesomedata/awesome-public-datasets) - topic-centric list of public datasets.
* [LeRobot](https://github.com/huggingface/lerobot) - open models, datasets, tools, and tutorials for robotics research.
* [MinerU](https://github.com/OpenDataLab/MinerU) - open-source document extraction tool for converting complex PDFs and Office files into Markdown/JSON.
* [OpenAI Cookbook](https://github.com/openai/openai-cookbook) - practical examples and guides for building and evaluating AI systems.

### Learning Paths

* [Dive into Deep Learning](https://d2l.ai/) - interactive deep learning book with code.
* [fast.ai Practical Deep Learning](https://course.fast.ai/) - practical deep learning course.
* [CS229 Machine Learning](https://cs229.stanford.edu/) - Stanford machine learning course.
* [CS231n Convolutional Neural Networks for Visual Recognition](https://cs231n.stanford.edu/) - computer vision fundamentals.
* [CS224N Natural Language Processing with Deep Learning](https://web.stanford.edu/class/cs224n/) - NLP and language model foundations.
* [CS324 Large Language Models](https://stanford-cs324.github.io/winter2022/) - large language model concepts, training, evaluation, and societal impact.
* [CS336 Language Modeling from Scratch](https://cs336.stanford.edu/) - implementation-heavy Stanford course on building, training, scaling, and evaluating language models.
* [Berkeley CS285 Deep Reinforcement Learning](https://rail.eecs.berkeley.edu/deeprlcourse/) - deep RL lectures and assignments.
