# 胡盛

- 电话：188-5665-3017
- 邮箱：hs3434@foxmail.com
- 个人网站：[hs3434.github.io](https://hs3434.github.io)
- **求职意向**：Python 后端开发

---

## 教育背景

**西北农林科技大学** ｜ 植物科学与技术专业 ｜ 本科 ｜ 2018.09 - 2022.07 ｜ GPA：3.35

- 毕业论文：《基于逻辑斯蒂回归确定小麦倒伏相关性状及抗倒性状指标》
- 参与项目：《Rhizobium Inoculation Enhances the Resistance of Alfalfa and Microbial Characteristics in Copper-Contaminated Soil》（大学生科创项目，参与作者）

## 工作经历

### 上海尤里卡信息科技有限公司 ｜ 生物信息工程师 ｜ 2025.04 - 至今

1. **helix（Python 后端 API）**：使用 FastAPI + Click + Pydantic v2 开发生物信息 API 服务，为自动化分析 pipeline 提供数据辅助接口；代码严格类型化，覆盖 pytest 单元测试；基于 systemd 部署上线
2. **rnaseq（自动化 pipeline 开发）**：使用 Python + Snakemake 构建 RNA-seq 自动化分析流程，Docker / Apptainer 容器化封装，20 核并行调度，config.yaml 驱动配置切换。在 Python 对象层抽象 Snakemake rule 的静态语法，实现流程模块的灵活组合
3. **服务端运维**：Linux 服务器日常维护，Nginx 反向代理配置，systemd 服务管理，多用户环境权限隔离

### 上海欧易生物医学科技有限公司 ｜ 生物信息研发工程师 ｜ 2022.08 - 2024.07

- 使用 Python + Docker + 云原生技术栈开发云平台生物信息工具，支撑医学转录组业务流程自动化
- 模块化、可复用的分析组件设计，支撑平台日常运营
- 平台地址：[cloud.oebiotech.com](https://cloud.oebiotech.com/#/home)

### 上海欧易生物医学科技有限公司 ｜ 生物信息实习生 ｜ 2021.10 - 2022.01

- 使用 R / Python 进行单细胞转录组数据处理，质控、常规分析、售后与个性化分析

## 项目经验

### k8s-llm-runtime：K8s vLLM 模型服务网关（个人实践项目）

- **目标**：学习 K8s 生态与 LLM 部署工程，动手搭建一套 Helm chart + Python lib 实现模型加载/卸载管理
- **实现**：双 Helm chart（llm-inference + llm-router）+ 三层 Python lib（K8sJobOperator / VLLMInferenceOperator / ModelOperator）；使用 K8s Lease 分布式锁解决 Router 多副本并发部署问题；ConfigMap 注入 aliases 避免镜像重建
- **可观测性**：Prometheus 业务级 metrics（chat_completions_duration_seconds 等）+ structlog JSON 日志
- **仓库**：[github.com/hs3434/k8s-llm-runtime](https://github.com/hs3434/k8s-llm-runtime) · v0.1.0 tagged
- **注**：个人学习项目，非生产环境经验；但对 K8s 核心概念（Pod / Deployment / Service / ConfigMap / Helm / RBAC）有完整的动手实践

### 脑机接口实时信号处理与解码软件（个人学习项目）

- 使用 PyQt + PyTorch + FastAPI 构建的实时 EEG 信号处理原型
- 模块化信号处理 pipeline（滤波 / ICA / 时频分析），PyTorch 实现的 CNN 时空解码器
- **仓库**：[github.com/hs3434/bci-pipeline-demo](https://github.com/hs3434/bci-pipeline-demo)

### 基于 Snakemake 的数据分析工作流框架（工作中产出的创新）

- 在实际工作中发现 Snakemake 静态 rule 语法限制流程模块复用，使用 Python 对象动态生成 rule 单元，实现任意两个适配模块的灵活拼接
- 参考博客：[不满 Snakemake 的静态 rule？我用 Python 对象动态构建了一条 RNA-seq 流水线](https://hs3434.github.io/2025/06/08/rnaseq-pipeline-engineering/)

### Linux 系统维护

- 长期租用 VPS 自建服务，维护 minio 对象存储、nextcloud、mysql 等服务
- 熟悉 Nginx 反向代理、systemd 服务管理、IP/TCP 网络协议及代理服务器搭建

## 技术博客

- [Transformer 从入门到上手](https://hs3434.github.io/2025/03/03/transformer1/)
- [GPT 风格 Transformer 解码 EEG：为什么、怎么做、踩了什么坑](https://hs3434.github.io/2025/06/08/transformer-eeg-decoding/)
- [从零搭一套端到端 EEG 信号处理工具链](https://hs3434.github.io/2025/06/08/eeg-signal-processing-toolchain/)

## 技能

- **编程语言**：Python（asyncio, type hints, pytest）、R、Matlab、Linux Shell
- **后端/API**：FastAPI、Pydantic v2、Click、RESTful API 设计
- **容器/编排**：Docker、Docker Compose、K8s（Pod / Deployment / Service / ConfigMap / Helm）
- **监控/日志**：Prometheus、structlog、Grafana（了解）
- **数据库**：MySQL、Minio（对象存储）
- **工具链**：Git、Snakemake、systemd、Nginx
- **证书/语言**：CET-4、C1 驾驶证

## 优势

具备较强的自主学习能力，对计算机技术有浓厚兴趣。工作中主动用工程化手段解决数据分析流程的编排问题，业余持续用个人项目学习 K8s、LLM 部署、深度学习等方向。能够快速上手新技术栈，并产出可用、可维护的代码。