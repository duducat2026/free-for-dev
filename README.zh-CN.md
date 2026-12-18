# free-for.dev（开发者免费资源大全）

如今，开发者和开源作者可以使用大量提供免费层级的服务，但要找全它们并做出明智的选择，往往需要花费不少时间。

这是一份面向开发者的免费层级软件（SaaS、PaaS、IaaS 等）及其他服务的清单。

本清单的范围仅限于基础设施开发者（系统管理员、DevOps 从业者等）可能觉得有用的内容。我们欢迎所有免费服务，但最好保持主题聚焦。边界有时比较模糊，因此这份清单带有主观取舍；如果你的贡献未被接受，请不要介意。

这份清单凝聚了 1600 多位贡献者通过 Pull Request、评审、想法和实际工作所付出的努力。欢迎继续贡献，添加更多服务，或移除那些免费政策已变更或已停止的服务。

[![Track Awesome List](vendor/badge-trackawesomelist.svg)](https://www.trackawesomelist.com/ripienaar/free-for-dev)

**注意**：本清单只收录"即服务"（as-a-Service）类产品，不收录自托管软件。要符合收录条件，服务必须提供免费层级（free tier），而不仅仅是免费试用。如果免费层按时间段提供，则必须至少持续一年。我们也会从安全角度审视免费层：SSO 可以接受，但把 TLS 限制为仅付费可用的服务不会被收录。

> 本文档为 free-for-dev 的中文翻译版，英文原版见 [README.md](README.md)。翻译仅供参考，各服务的免费额度以官方页面为准。

# 目录


  * [主要云服务商的永久免费额度](#主要云服务商)
  * [云管理方案](#云管理方案)
  * [分析事件与统计](#分析事件与统计)
  * [API数据与机器学习](#api数据与机器学习)
  * [制品仓库](#制品仓库)
  * [BaaS后端即服务](#baas后端即服务)
  * [低代码平台](#低代码平台)
  * [CDN与防护](#cdn与防护)
  * [CI与CD](#ci与cd)
  * [CMS内容管理系统](#cms内容管理系统)
  * [代码生成](#代码生成)
  * [代码质量](#代码质量)
  * [代码搜索与浏览](#代码搜索与浏览)
  * [崩溃与异常处理](#崩溃与异常处理)
  * [地图数据可视化](#地图数据可视化)
  * [托管数据服务](#托管数据服务)
  * [设计与UI](#设计与ui)
  * [开发者博客站点](#开发者博客站点)
  * [DNS](#dns)
  * [Docker相关](#docker相关)
  * [域名](#域名)
  * [教育与职业发展](#教育与职业发展)
  * [电子邮件](#电子邮件)
  * [特性开关管理平台](#特性开关管理平台)
  * [字体](#字体)
  * [表单](#表单)
  * [生成式AI](#生成式ai)
  * [IaaS基础设施即服务](#iaas基础设施即服务)
  * [IDE与代码编辑](#ide与代码编辑)
  * [国际手机号验证API与SDK](#国际手机号验证api与sdk)
  * [问题跟踪与项目管理](#问题跟踪与项目管理)
  * [日志管理](#日志管理)
  * [移动应用分发与反馈](#移动应用分发与反馈)
  * [管理系统](#管理系统)
  * [消息与流处理](#消息与流处理)
  * [杂项](#杂项)
  * [监控](#监控)
  * [PaaS平台即服务](#paas平台即服务)
  * [包构建系统](#包构建系统)
  * [支付与账单集成](#支付与账单集成)
  * [隐私管理](#隐私管理)
  * [截图API](#截图api)
  * [Flutter相关与无Mac构建iOS应用](#flutter相关与无mac构建ios应用)
  * [搜索](#搜索)
  * [安全与PKI](#安全与pki)
  * [认证授权与用户管理](#认证授权与用户管理)
  * [源代码仓库](#源代码仓库)
  * [存储与媒体处理](#存储与媒体处理)
  * [隧道WebRTC与WebSocket等服务](#隧道webrtc与websocket等服务)
  * [测试](#测试)
  * [团队协作工具](#团队协作工具)
  * [翻译管理](#翻译管理)
  * [访客会话录制](#访客会话录制)
  * [Web托管](#web托管)
  * [评论平台](#评论平台)
  * [远程桌面工具](#远程桌面工具)
  * [其他免费资源](#其他免费资源)
  * [周易星盘专区](#周易星盘专区)

## 主要云服务商

  * [Google Cloud Platform](https://cloud.google.com)
    * [App Engine](https://cloud.google.com/appengine) - 每天 28 个前端实例小时、9 个后端实例小时
    * [Cloud Firestore](https://cloud.google.com/firestore) - 1GB 存储，每天 50,000 次读取、20,000 次写入、20,000 次删除
    * [Compute Engine](https://cloud.google.com/compute) - 1 台非抢占式 e2-micro 实例、30GB HDD、5GB 快照存储（限特定区域），每月 1GB 从北美到所有区域目的地（中国和澳大利亚除外）的网络出站流量
    * [Cloud Storage](https://cloud.google.com/storage) - 5GB 存储、1GB 网络出站流量
    * [Cloud Shell](https://cloud.google.com/shell) - 基于 Web 的 Linux Shell/主力 IDE，带 5GB 持久化存储。每周限用 60 小时
    * [Cloud Pub/Sub](https://cloud.google.com/pubsub) - 每月 10GB 消息量
    * [Cloud Functions](https://cloud.google.com/functions) - 每月 200 万次调用（含后台调用和 HTTP 调用）
    * [Cloud Run](https://cloud.google.com/run) - 每月 200 万次请求、360,000 GB-秒内存、180,000 vCPU-秒计算时间，每月 1GB 北美出站流量
    * [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine) - 一个单可用区集群免收集群管理费。每个用户节点按标准 Compute Engine 价格计费
    * [BigQuery](https://cloud.google.com/bigquery) - 每月 1TB 查询量、每月 10GB 存储
    * [Cloud Build](https://cloud.google.com/build) - 每天 120 分钟构建时长
    * [Google Colab](https://colab.research.google.com/) - 免费的 Jupyter Notebook 开发环境。
    * [Kaggle](https://www.kaggle.com/) - 提供 4 核 CPU、30GB 内存的 Jupyter Notebook 计算环境，无每周用量限制。完成手机号验证后，可免费使用 1 块 Nvidia Tesla P100 GPU 或 2 块 Nvidia Tesla T4 GPU，每周限 30 GPU 小时。完成身份验证后，可免费使用 1 个 TPU v3-8（96 核 CPU、330GB 内存），每周限 20 小时。详见[技术规格](https://www.kaggle.com/docs/notebooks#technical-specifications)。
    * [ChromeRemoteDesktop](https://remotedesktop.google.com/) - 免费远程桌面应用，设备数量几乎无限制。Google 旗下产品，需要 Google 账号。
    * [Google AI Studio](https://aistudio.google.com/) - 免费使用 Gemini 3.5 Flash、Gemini 3 Flash 和 Gemma 4 模型。Flash 免费层提供每分钟 5 次请求、每天 20 次请求、每分钟 25 万输入 token；Gemma 4 免费层提供每分钟 30 次请求、每天 14,400 次请求，但每分钟（仅）16k 输入 token。
    * 完整详细清单 - https://cloud.google.com/free

  * [Amazon Web Services](https://aws.amazon.com)
    * [CloudFront](https://aws.amazon.com/cloudfront/) - 每月 1TB 出站流量、1000 万次 HTTP 请求、200 万次函数调用
    * [CloudWatch](https://aws.amazon.com/cloudwatch/) - 10 个自定义指标和告警、100 万次 API 请求、5GB 日志数据摄入和 5GB 日志归档
    * [CodeBuild](https://aws.amazon.com/codebuild/) - 每月 100 分钟构建时长
    * [CodeCommit](https://aws.amazon.com/codecommit/) - 5 个活跃用户、每账号 5000 个仓库、每月 50GB 存储和 1 万次请求
    * [CodePipeline](https://aws.amazon.com/codepipeline/) - 每月 1 条活跃流水线
    * [DynamoDB](https://aws.amazon.com/dynamodb/) - 25GB NoSQL 数据库
    * [Lambda](https://aws.amazon.com/lambda/) - 每月 100 万次请求
    * [SNS](https://aws.amazon.com/sns/) - 每月 100 万次发布
    * [SES](https://aws.amazon.com/ses/) - 每月 3,000 封邮件（限 6 个月）
    * [SQS](https://aws.amazon.com/sqs/) - 100 万次消息队列请求
    * 完整详细清单 - https://aws.amazon.com/free/

  * [Microsoft Azure](https://azure.microsoft.com)
    * [App Service](https://azure.microsoft.com/services/app-service/) - 10 个 Web、移动或 API 应用（每天 60 CPU 分钟）
    * [Functions](https://azure.microsoft.com/services/functions/) - 每月 100 万次请求
    * [DevTest Labs](https://azure.microsoft.com/services/devtest-lab/) - 快速、简便、精简地搭建开发测试环境
    * [Active Directory](https://azure.microsoft.com/services/active-directory/) - 500,000 个对象
    * [Active Directory B2C](https://azure.microsoft.com/services/active-directory/external-identities/b2c/) - 每月 50,000 个存储用户
    * [Azure DevOps](https://azure.microsoft.com/services/devops/) - 5 个活跃用户、无限私有 Git 仓库
    * [Azure Pipelines](https://azure.microsoft.com/services/devops/pipelines/) - 1 个免费作业，单作业限 60 分钟，Linux、macOS 和 Windows 每月共 1800 分钟
    * [Microsoft IoT Hub](https://azure.microsoft.com/services/iot-hub/) - 每天 8,000 条消息
    * [Load Balancer](https://azure.microsoft.com/services/load-balancer/) - 750 小时、15GB 数据处理和 5 条规则（限 12 个月）
    * [Notification Hubs](https://azure.microsoft.com/services/notification-hubs/) - 100 万次推送通知
    * [Bandwidth](https://azure.microsoft.com/pricing/details/bandwidth/) - 15GB 出站流量（限 12 个月）
    * [Cosmos DB](https://azure.microsoft.com/services/cosmos-db/) - 25GB 存储和 1000 RU 预置吞吐量
    * [Static Web Apps](https://azure.microsoft.com/pricing/details/app-service/static/) - 构建、部署和托管静态应用与无服务器函数，免费 SSL、认证/授权和自定义域名
    * [Storage](https://azure.microsoft.com/services/storage/) - 100GB LRS 事务（Azure Files）、5GB Blob 存储、10GB LRS 归档存储、2 块 64GB SSD（限 12 个月）
    * [Cognitive Services](https://azure.microsoft.com/services/cognitive-services/) - AI/ML API（计算机视觉、翻译、人脸检测、机器人等），免费层含有限次数的调用
    * [Cognitive Search](https://azure.microsoft.com/services/search/#features) - 基于 AI 的搜索与索引服务，10,000 篇文档以内免费
    * [Azure Kubernetes Service](https://azure.microsoft.com/services/kubernetes-service/) - 托管 Kubernetes 服务，集群管理免费
    * [Event Grid](https://azure.microsoft.com/services/event-grid/) - 每月 10 万次操作
    * [Service Bus](https://azure.microsoft.com/products/service-bus/) - 标准层基础单元 750 小时和 1300 万次操作（限 12 个月）
    * 完整详细清单 - https://azure.microsoft.com/free/

  * [Oracle Cloud](https://www.oracle.com/cloud/)
    * 计算
       - 2 台基于 AMD 的计算虚拟机，每台 1/8 OCPU 和 1GB 内存
       - 2 个基于 Arm 的 Ampere A1 核心和 12GB 内存，可用作 1 台或最多 2 台虚拟机
       - 实例[被判定为闲置](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm#compute__idleinstances)时会被回收
    * 块存储 - 2 个卷，共 200GB（用于计算实例）
    * 对象存储 - 10GB
    * 负载均衡器 - 1 个实例，10 Mbps
    * 数据库 - 2 个数据库，每个 20GB
    * 监控 - 5 亿个摄入数据点、10 亿个检索数据点
    * 带宽 - 每月 10TB 出站流量，x64 虚拟机限速 50 Mbps，ARM 虚拟机限速 500 Mbps × 核心数
    * 公网 IP - 虚拟机 2 个 IPv4，负载均衡器 1 个 IPv4
    * 通知 - 每月 100 万次投递、每月 1000 封邮件
    * 完整详细清单 - https://www.oracle.com/cloud/free/

  * [IBM Cloud](https://www.ibm.com/cloud/free/)
    * Cloudant 数据库 - 1GB 数据存储
    * Db2 数据库 - 100MB 数据存储
    * API Connect - 每月 50,000 次 API 调用
    * 可用性监控 - 每月 300 万个数据点
    * 日志分析 - 每天 500MB 日志
    * 完整详细清单 - https://www.ibm.com/cloud/free/

  * [Cloudflare](https://www.cloudflare.com/)
    * [应用服务](https://www.cloudflare.com/plans/) - 不限数量域名的免费 DNS、DDoS 防护、CDN 及免费 SSL、防火墙规则和页面规则、WAF、Bot 缓解、免费不计量速率限制（每域名 1 条规则）、分析统计、邮件转发
    * [Zero Trust 与 SASE](https://www.cloudflare.com/plans/zero-trust-services/) - 最多 50 个用户、24 小时活动日志、3 个网络位置
    * [Cloudflare Tunnel](https://www.cloudflare.com/products/tunnel/) - 可通过隧道将本地运行的 HTTP 端口暴露到 trycloudflare.com 的随机子域名，使用[快速隧道](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare/)无需账号。更多功能（TCP 隧道、负载均衡、VPN）见 [Zero Trust](https://www.cloudflare.com/products/zero-trust/) 免费计划。
    * [Workers](https://developers.cloudflare.com/workers/) - 在 Cloudflare 全球网络上免费部署无服务器代码，每天 10 万次请求。
    * [Workers KV](https://developers.cloudflare.com/kv) - 每天 10 万次读请求、1000 次写请求、1000 次删除请求、1000 次列表请求，1GB 数据存储
    * [R2](https://developers.cloudflare.com/r2/) - 每月 10GB 存储、100 万次 A 类操作、1000 万次 B 类操作
    * [D1](https://developers.cloudflare.com/d1/) - 每天读取 500 万行、写入 10 万行，1GB 存储
    * [Pages](https://developers.cloudflare.com/pages/) - 在 Cloudflare 快速、安全的全球网络上开发和部署 Web 应用。每月 500 次构建、100 个自定义域名、集成 SSL、不限访问席位、不限预览部署，并通过与 Cloudflare Workers 集成实现全栈能力。
    * [Queues](https://developers.cloudflare.com/queues/) - 每月 100 万次操作
    * [TURN](https://developers.cloudflare.com/calls/turn/) - 每月 1TB 免费（出站）流量。

  * [Zoho](https://www.zoho.com) - 以电子邮件服务起家，如今提供一整套服务，其中部分有免费计划。提供免费计划的服务如下：
    * [Catalyst by Zoho](https://catalyst.zoho.com) - PaaS/全栈云平台，提供慷慨的[免费层](https://catalyst.zoho.com/free-tier.html)
    * [Zoho Apptics](https://www.zoho.com/apptics/) - 统一且可落地的产品分析，用于监控移动、Web 和桌面应用的性能、分析用户行为并收集反馈，提供慷慨的永久免费计划。
    * [Email](https://zoho.com/mail) - 5 个用户以内免费。每用户 5GB、附件上限 25MB，1 个域名。
    * [Zoho Assist](https://www.zoho.com/assist) - 永久免费计划包含 1 个并发远程支持许可和 5 台无人值守计算机的访问许可，时长不限，专业和个人用途均可。
    * [Sprints](https://zoho.com/sprints) - 5 个用户以内免费，5 个项目、500MB 存储。
    * [Docs](https://zoho.com/docs) - 5 个用户以内免费，上传上限 1GB、存储 5GB。附带 Zoho 办公套件（Writer、Sheets 和 Show）。
    * [Projects](https://zoho.com/projects) - 3 个用户以内免费，2 个项目、附件上限 10MB。同一计划也适用于 [Bugtracker](https://zoho.com/bugtracker)。
    * [Connect](https://zoho.com/connect) - 团队协作，25 个用户以内免费，含 3 个群组、3 个自定义应用、3 个看板、3 份手册、10 个集成，以及频道、活动和论坛。
    * [Meeting](https://zoho.com/meeting) - 最多 3 名会议参与者和 10 名网络研讨会观众。
    * [Vault](https://zoho.com/vault) - 个人可用的密码管理。
    * [Showtime](https://zoho.com/showtime) - 另一款会议软件，适用于最多 5 名参与者的远程培训会话。
    * [Notebook](https://zoho.com/notebook) - Evernote 的免费替代品。
    * [Wiki](https://zoho.com/wiki) - 3 个用户以内免费，50MB 存储、不限页面数、zip 备份、RSS 与 Atom 订阅、访问控制和可自定义 CSS。
    * [Subscriptions](https://zoho.com/subscriptions) - 周期性账单管理，20 个客户/订阅和 1 个用户以内免费，支付托管全部由 Zoho 完成。保留最近 40 项订阅指标
    * [Checkout](https://zoho.com/checkout) - 产品账单管理，3 个页面、最多 50 笔支付。
    * [Desk](https://zoho.com/desk) - 客户支持管理，3 个客服、私有知识库和邮件工单。与 [Assist](https://zoho.com/assist) 集成，含 1 名远程技术员和 5 台无人值守计算机。
    * [Cliq](https://zoho.com/cliq) - 团队聊天软件，100GB 存储、不限用户数、每频道 100 人，支持 SSO。
    * [Campaigns](https://zoho.com/campaigns) - 邮件营销
    * [Forms](https://zoho.com/forms) - 表单创建
    * [Sign](https://zoho.com/sign) - 无纸化签名
    * [Surveys](https://zoho.com/surveys) - 在线问卷
     * [Bookings](https://zoho.com/bookings) - 预约排期

**[⬆️ 返回目录](#目录)**

## 云管理方案

  * [Brainboard](https://www.brainboard.co) - 协作式解决方案，可视化地端到端构建和管理云基础设施。
  * [Cloud 66](https://www.cloud66.com/) - 个人项目免费（含 1 台部署服务器、1 个静态站点）。Cloud 66 提供在任意云上构建、部署和扩展应用所需的一切，让你不必为"服务器那些事"头疼。
  * [Cloud Cost Analyzer](https://cca.dragonfractal.com/) - 扫描 AWS 和 Azure 的成本浪费，内置 92 项自动检查，包括闲置 NAT 网关、gp2 卷和超配实例。通过只读、开发者优先的 CLI 给出节省估算。免费层支持单个 AWS 账号每次扫描最多 5,000 个资源。付费层增加资源 ID 和精确的修复步骤。
  * [deployment.io](https://deployment.io) - Deployment.io 帮助开发者在 AWS 上自动化部署。免费层中，单个开发者可部署不限数量的静态站点、Web 服务和环境。每月免费提供 10 次作业执行，免费层包含预览和自动部署。
  * [Parsivex](https://www.parsivex.com) - Parsivex 扫描你的 AWS 账号，找出闲置 EC2、未挂载 EBS、超配 RDS、过期快照、NAT 网关过度使用等问题。免费层提供单个 AWS 账号每月一次扫描，返回每月总浪费金额及分类明细。付费计划可查看逐项发现和定时重新扫描。
  * [Pulumi](https://www.pulumi.com/) - 现代化的基础设施即代码平台，让你用熟悉的编程语言和工具来构建、部署和管理云基础设施。
  * [scalr.com](https://scalr.com/) - Scalr 是一款 Terraform 自动化与协作（TACO）产品，用于更好地协作和自动化管理由 Terraform 管理的基础设施与配置。完整支持 Terraform CLI、集成 OPA、分层配置模型。无 SSO 附加费。所有功能全部包含。每月最多 50 次运行免费。

**[⬆️ 返回目录](#目录)**

## 源代码仓库

  * [Bitbucket](https://bitbucket.org/) - 不限数量的公共和私有 Git 仓库，最多 5 个用户，带 Pipelines CI/CD
  * [Codeberg](https://codeberg.org/) - 面向免费和开源项目的不限数量公共/私有 Git 仓库（协作者不限）。基于 [Forgejo](https://forgejo.org/)。静态网站托管见 [Codeberg Pages](https://codeberg.page/)，CI/CD 托管见 [Codeberg CI](https://docs.codeberg.org/ci/)，翻译托管见 [Codeberg Translate](https://translate.codeberg.org/)。还包含软件包与容器托管、项目管理和 Issue 跟踪
  * [framagit.org](https://framagit.org/) - Framagit 是 Framasoft 基于 GitLab 搭建的软件锻造平台，包含 CI、静态页面、项目主页和 Issue 跟踪。
  * [GitGud](https://gitgud.io) - 不限数量的私有和公共仓库。永久免费。基于 GitLab 和 Sapphire。包含 CI/CD、静态托管、容器镜像仓库、项目管理和 Issue 跟踪。
  * [GitHub](https://github.com/) - 不限数量的公共仓库和私有仓库（协作者不限）。包含 CI/CD、开发环境、静态托管、软件包与容器托管、项目管理和 AI Copilot
  * [gitlab.com](https://about.gitlab.com/) - 不限数量的公共和私有 Git 仓库，最多 5 名协作者。包含 CI/CD、静态托管、容器镜像仓库、项目管理和 Issue 跟踪
  * [heptapod.net](https://foss.heptapod.net/) - Heptapod 是 GitLab 社区版的友好分支，提供 Mercurial 支持
  * [pijul.com](https://pijul.com/) - 不限使用的免费开源分布式版本控制系统。其特色基于严谨的补丁理论，易学、易用、易分发。解决了 git/hg/svn/darcs 的许多问题。
  * [projectlocker.com](https://projectlocker.com) - 1 个免费私有项目（Git 和 Subversion），50MB 空间
  * [RocketGit](https://rocketgit.com) - 基于 Git 的仓库托管。不限数量的公共和私有仓库。
  * [savannah.gnu.org](https://savannah.gnu.org/) - 面向自由软件项目（GNU 项目）的协作式软件开发管理系统
  * [savannah.nongnu.org](https://savannah.nongnu.org/) - 面向自由软件项目（非 GNU 项目）的协作式软件开发管理系统
  * [Upstream](https://upstream.codes/) - 每秒超过 10,000 次 push，最快的 Git 托管。100 个免费仓库（公共或私有），支持 LFS、合并检查、语义化代码搜索和 AI

**[⬆️ 返回目录](#目录)**

## API数据与机器学习

  * [Abstract API](https://www.abstractapi.com) - 面向多种场景的 API 套件，包括 IP 地理定位、手机号验证、邮箱验证等。
  * [AlphaAI](https://alphai.io/developers) - 财经新闻 API 和 MCP 服务器。每篇文章都带有按股票代码的影响分析、分类和 1-10 的相关性评分，SEC Form 4 内部人申报会被转化为评分事件。免费层在 REST 和 MCP 上均为每分钟 20 次、每天 100 次请求，无需绑卡。
  * [AnyHook](https://anyhook.net) - 入站 Webhook 中继：把 Stripe、GitHub 或 LINE 机器人的 webhook 指向它，它会先存储每个事件再投递给你的处理器，端点宕机时自动重试，并保留可重放的日志。可通过 API 创建端点，无需账号。免费计划含每月 3,000 个事件、1 个应用、3 次重试和 3 天保留期，无需信用卡。
  * [Apify](https://www.apify.com/) - 网页抓取与自动化平台，可为任意网站创建 API 并提取数据。提供现成爬虫、集成代理和定制方案。免费计划每月含 5 美元平台额度。
  * [APITemplate.io](https://apitemplate.io) - 通过简单 API 或 Zapier、Airtable 等自动化工具自动生成图片和 PDF 文档。无需 CSS/HTML。免费计划每月 50 张图片、3 个模板。
  * [APIVerve](https://apiverve.com) - 即时访问 430 多个 API，注重质量、一致性和可靠性。免费计划每月 200 积分，无需信用卡。
  * [App AI Gateway](https://appaigateway.com/) - 供 iOS 应用调用 AI 服务商的网关/代理，无需在应用内置服务商密钥或自建后端。通过 App Attest 只允许来自你真实应用的请求，并按用户和应用设置速率限制与预算。免费计划每月 1,000 次请求，无需绑卡。
  * [AssetFeed](https://assetfeed.com/models) - AI 文本检测、OCR、文本嵌入、重排序和财经新闻分类模型。免费计划含 100 积分，浏览器内运行的 AI 模型部分请求免费。
  * [Beeceptor](https://beeceptor.com) - 无代码云端平台，用于模拟和调试多协议 API（REST、SOAP、gRPC 和 GraphQL），提供即时服务器、基于规则的逻辑、CRUD 与有状态模拟、代理和 CORS 管理，加速集成与测试。免费计划每天 50 次请求，并提供公共仪表盘/端点，任何拿到仪表盘 URL 的人都可查看提交的请求和响应。
  * [Beliq](https://beliq.eu) - 欧洲电子发票 REST API 平台，支持电子发票的生成、验证和投递。免费计划每月 20 份正式单据，另加每月 400 份沙箱单据（无需绑卡）。
  * [BigDataCloud](https://www.bigdatacloud.com/) - 为现代 Web 提供快速、准确且免费（不限量或每月 1 万-5 万次）的 API，如 IP 地理定位、反向地理编码、网络洞察、邮箱和手机号验证、客户端信息等。
  * [Brave Search API](https://brave.com/search/api/) - 独立的网页、新闻、图片、视频搜索及 AI/LLM 上下文 API，适用于 RAG 流水线和 AI 智能体。免费层每月含 5 美元额度（需信用卡验证）。
  * [Browse AI](https://www.browse.ai) - 提取和监控网页数据。每月免费 1000 积分，相当于 1000 次并发请求。
  * [Calendarific](https://calendarific.com) - 企业级公共节假日 API 服务，覆盖 200 多个国家。免费计划每月 500 次调用。
  * [Canopy](https://www.canopyapi.co/) - 获取 Amazon.com 商品、搜索和类目数据的 GraphQL API。免费计划每月 100 次调用。
  * [CarAPI.dev](https://carapi.dev) - 全面的汽车数据 API，含 VIN 解码、被盗车辆查询、车辆估值、年检数据等。免费层每月 100 次请求，覆盖全部 9 个端点。
  * [CatchDoms](https://catchdoms.com) - 聚合 16 个交易市场的过期/即将删除域名列表，附带 SEO 增强数据（外链、Trust Flow、Wayback 历史）和质量评分。免费计划：10 条解锁列表、5 个收藏、3 个保存的搜索。注册即享 7 天 Pro 试用，含完整 REST API 和 MCP 服务器访问。
  * [Cloudmersive](https://cloudmersive.com/) - 实用工具 API 平台，可完整访问庞大的 API 库，包括文档转换、病毒扫描等，每月 600 次调用，仅限北美可用区，单文件最大 2.5MB。
  * [CometML](https://www.comet.com/site/) - MLOps 平台，涵盖实验跟踪、模型生产管理、模型注册表和完整数据血缘，覆盖从训练到生产的全流程。个人和学术用途免费。
  * [Commerce Layer](https://commercelayer.io) - 可组合商务 API，可从任意前端构建、下单和管理订单。开发者计划每月免费 100 笔订单、最多 1,000 个 SKU。
  * [Composio](https://composio.dev/) - 面向 AI 智能体和 LLM 的集成平台。可集成智能体互联网上的 200 多种工具。
  * [Context.dev](https://www.context.dev/) - 网页抓取 API，每月 1,000 API 积分（1,000 次标准抓取），另加 10,000 次一次性 Logo Link 请求，无需信用卡。
  * [Conversion Tools](https://conversiontools.io/) - 在线文件转换器，支持文档、图片、视频、音频和电子书。提供 REST API，以及 Node.js、PHP、Python 库。支持最大 50GB 文件（付费计划）。免费层受文件大小（20MB）和转换次数（每天 30 次、每月 300 次）限制。
  * [cors.dev](https://cors.dev/) - 用于在前端代码中调用第三方 API 的 CORS 代理：在任意 HTTPS URL 前加上 `https://proxy.cors.dev/` 即可。GET 和 HEAD 请求免费，无需注册或 API key，每 IP 每分钟 600 次请求，响应最大 1 MiB，无月度配额。
  * [Country-State-City Microservice API](https://country-state-city.rebuscando.info/) - 提供国家、地区、省份、城市、邮编等丰富信息的 API 与微服务。免费层每天最多 100 次请求。
  * [Coupler](https://www.coupler.io/) - 在应用之间同步数据的数据集成工具。可创建实时仪表盘和报表、转换和处理数值、收集并备份洞察。免费计划限 1 个用户、1 个数据连接、1 个数据源和 1 个数据目的地，且需手动刷新数据。
  * [CraftMyPDF](https://craftmypdf.com) - 通过拖拽编辑器和简单 API，从可复用模板自动生成 PDF 文档。免费计划每月 100 份 PDF、3 个模板。
  * [Crystal Ball Markets rates API](https://crystalballmarkets.com/markets/rates-api) - 以 JSON 提供汇率、实时行情和各国金价。免费、无需注册，每分钟最多 60 次请求。仅需保留可见的出处链接。
  * [Cube](https://cube.dev/) - Cube 帮助数据工程师和应用开发者从现代数据存储中获取数据，组织成一致的定义，并交付给每个应用。使用 Cube 最快的方式是 Cube Cloud，其免费层每天限 1,000 次查询。
  * [CurlHub](https://curlhub.io) - 用于检查和调试 API 调用的代理服务。免费计划每月 10,000 次请求。
  * [CurrencyBeacon](https://currencybeacon.com/) - 面向金融科技应用的实时货币数据 API。免费计划每月 5,000 次调用。
  * [CustomJS](https://www.customjs.space) - HTML 转 PDF、PDF 转 PNG/文本，以及 PDF 合并/提取等 API。免费层每月 600 次调用。
  * [Data Fetcher](https://datafetcher.com) - 无代码将 Airtable 连接到任意应用或 API。类似 Postman 的界面，可在 Airtable 中运行 API 请求。预置数十个应用的集成。免费计划每月 100 次运行。
  * [Dataimporter.io](https://www.dataimporter.io) - 用于连接、清洗数据并导入 Salesforce 的工具。免费计划每月最多 20,000 条记录。
  * [Datalore](https://datalore.jetbrains.com) - JetBrains 出品的 Python 笔记本。每月含 10GB 存储和 120 小时运行时长。
  * [DB Designer](https://www.dbdesigner.net/) - 云端数据库模式设计与建模工具，免费入门计划含 2 个数据库模型、每个模型 10 张表。
  * [DB-IP](https://db-ip.com/api/free) - 免费 IP 地理定位 API，每 IP 每天 1000 次请求。CC-BY 4.0 许可的精简数据库同样免费。
  * [DeepAR](https://developer.deepar.ai) - 一个 SDK 即可为任意平台提供增强现实人脸滤镜。免费计划最多 10 个月活跃用户（MAU），可同时追踪最多 4 张人脸
  * [Deepnote](https://deepnote.com) - 新型数据科学笔记本。兼容 Jupyter，支持实时协作并在云端运行。免费层含不限个人项目、不限基础机器（5GB 内存、2 vCPU），团队最多 3 名编辑者。
  * [Disease.sh](https://disease.sh/) - 免费 API，提供准确数据，用于构建新冠相关的实用应用。
  * [DocSpring](https://docspring.com) - 填写 PDF 表单、生成 PDF 和 Word 文档、收集电子签名。免费开发者计划含不限测试 PDF、每月 10 份正式填充 PDF。最多 10 个模板、2 个用户、2 个集成。无需信用卡，无时间限制。
  * [Doczilla](https://www.doczilla.app/) - SaaS API，直接从 HTML/CSS/JS 代码生成截图或 PDF。免费计划每月 250 份文档。
  * [Doppio](https://doppio.sh/) - 托管 API，采用顶级渲染技术生成并私密存储 PDF 和截图。免费计划每月 400 份 PDF 和截图。
  * [Doqlo](https://doqlo.com/) - 通过 Web 应用或公共 API，从 CSV 批量填充和邮件合并 PDF 表单。免费计划每月 100 份输出 PDF。
  * [Dynamic Document API](https://dynamicdocumentapi.com/) - 将数据转化为像素级精准的 PDF 和图片。免费计划每月 50 次渲染，可使用模板库中的 2 个模板或自己的模板。
  * [DynamicDocs](https://advicement.io) - 基于 LaTeX 模板，通过 JSON 转 PDF API 生成 PDF 文档。免费计划每月 50 次 API 调用，可访问模板库。
  * [Earnings Feed](https://earningsfeed.com/api) - 实时 SEC 申报文件、内部人交易和机构持仓 API。免费层每分钟 15 次请求。
  * [Estuary](https://estuary.dev/) - 实时数据集成平台，支持 CDC、流式和批量数据集成，提供 200 多个托管连接器。免费计划每月 10GB 数据搬运量、最多 2 个连接器实例，无时间限制，无需信用卡。
  * [Export SDK](https://exportsdk.com) - PDF 生成 API，带拖拽模板编辑器，提供 SDK 和无代码集成。免费计划每月 250 页、不限用户、3 个模板。
  * [Financial Data](https://financialdata.net/) - 股市与金融数据 API。免费计划每天 300 次请求。
  * [finlight](https://finlight.me) - 实时财经新闻 API，带实体解析（股票代码、ISIN）和情感标注，支持 REST、WebSocket、webhook 和 MCP 服务器。免费层：REST 和 MCP 均为每月 5,000 次请求，文章延迟 12 小时，无需绑卡。
  * [Firecrawl](https://www.firecrawl.dev/) - 爬取网站并转换为干净的、可供 LLM 使用的 Markdown 或结构化数据的 API，自动处理 JavaScript 渲染、代理和速率限制。免费计划每月 1,000 积分，无需信用卡。
  * [flaky](https://flakyapi.dev) - 模拟 API：粘贴你的 JSON，即可模拟延迟、错误、请求失败、畸形响应等 API 问题。无 key 每天 1,000 次请求，免费 key 每天 10,000 次请求。没有付费层。
  * [Formfeed](https://formfeed.dev) - 通过简单 API 或 Zapier、Make 等自动化工具，从 JSON 生成 PDF 和图片的 API。免费计划每月 100 次免费 PDF 转换。
  * [FraudLabs Pro](https://www.fraudlabspro.com) - 筛查订单交易中的信用卡支付欺诈。该 REST API 基于订单输入参数检测所有可能的欺诈特征。免费 Micro 计划每月 500 笔交易。
  * [FreeIPAPI](https://freeipapi.com) - 免费、快速、可靠的 IP 地理定位 API，商业和非商业用途均可，返回 JSON
  * [Geolocated.io](https://geolocated.io) - 多大洲服务器的 IP 地理定位 API，免费计划每天 2,000 次请求。
  * [Hex](https://hex.tech/) - 面向笔记本、数据应用和知识库的协作数据平台。免费社区层最多 5 个项目。
  * [Hook0](https://www.hook0.com/) - Hook0 是开源的 Webhook 即服务（WaaS），让在线产品轻松提供 webhook。免费每天最多分发 100 个事件，历史保留 7 天。
  * [Hoppscotch](https://hoppscotch.io) - 免费、快速、美观的 API 请求构建器。
  * [HS Ping](https://hsping.com) - 多国 HS（协调制度）和 HTS（协调关税制度）编码查询 API，免费计划每天 100 次查询。
  * [huggingface.co](https://huggingface.co) - 为 PyTorch、TensorFlow 和 JAX 构建、训练和部署 NLP 模型。每月免费最多 3 万输入字符。
  * [Insomnia](https://insomnia.rest) - 开源 API 客户端，用于设计和测试 API，支持 REST 和 GraphQL
  * [Inngest](https://www.inngest.com) - 面向 TypeScript、Python 和 Go 的持久执行与事件驱动工作流。Hobby 计划免费，每月 5 万次执行、5 个并发步骤、50 万个事件摄入，无需信用卡。
  * [Invantive Cloud](https://cloud.invantive.com/) - 通过 Invantive SQL 或 OData4（通常配合 Power BI 或 Power Query）访问 Exact Online、Twinfield、ActiveCampaign、Visma 等 70 多个（云）平台。含数据复制和交换。面向开发者和实施顾问的免费计划。特定平台免费，数据量有限制。
  * [ipwho.org 的 IP 地理定位 API](https://ipwho.org/) - 每天 2,000 次免费请求。快速的企业级 API，非企业级价格。深受开发者、企业、政府和教育客户信赖。服务器遍布 12 个以上区域。
  * [IP Geolocation API](https://www.abstractapi.com/ip-geolocation-api) - Abstract 出品的 IP 地理定位 API，允许 1,000 次免费请求。
  * [IPGeolocation.io](https://ipgeolocation.io/) - IP 地理定位 API，免费开发者计划每天 1,000 API 积分，允许生产和商业用途。
  * [ip-api](https://ip-api.com) - IP 地理定位 API，非商业用途免费，无需 API key，免费计划同一 IP 限每分钟 45 次请求。
  * [IP.City](https://ip.city) - 每天 100 次免费 IP 地理定位请求
  * [IP2Location.io](https://www.ip2location.io/) - 免费增值、快速、可靠的 IP 地理定位 API。可获取城市、坐标、ISP、ASN、AS 等数据。免费计划每月 5 万积分。IP2Location.io 还提供每月 500 次免费 WHOIS 和托管域名查询。可查看域名注册详情、查找托管在特定 IP 上的域名。升级付费计划解锁更多功能。
  * [Proxmint GeoIP](https://proxmint.com/tools/ip-lookup) — 免费的 IP → 国家/城市/ASN JSON API，无需 key，CORS 开放。基于 MaxMind GeoLite2。
  * [ip2geo.dev](https://ip2geo.dev) - IP 地理定位 API，将 IP 地址转换为城市、国家、时区、ASN 和货币等位置数据。免费计划每月 1,000 次请求。
  * [IP99](https://ip99.com/) - IP 风险与地理定位 API，含被动 DNS 和证书透明度数据。无 key 免费：每天 500 次 IP 查询；每天 10 次域名/证书试用查询。
  * [ipaddress.sh](https://ipaddress.sh) - 以不同[格式](https://about.ipaddress.sh/)获取公网 IP 地址的简单服务。
  * [ipapi.is](https://ipapi.is/) - 开发者为开发者打造的可靠 IP 地址 API，拥有业界最佳的托管（机房 IP）检测能力。免费计划无需注册即可查询 1000 次。
  * [ipapi](https://ipapi.co/) - Kloudend, Inc 出品的 IP 地址位置 API，构建于 AWS 之上的可靠地理定位 API，财富 500 强信赖之选。免费层无需注册，每月 3 万次查询（每天 1000 次）。
  * [ipbase.com](https://ipbase.com) - IP 地理定位 API，永久免费计划每月 150 次请求。
  * [IPDatum](https://www.ipdatum.com) - IPv4/IPv6 地理定位、ASN，以及带置信半径的 12 信号 VPN/代理/Tor/云/anycast 分类 API。免费层无需注册每天 1,000 次请求，申请免费 API key 后每天 50,000 次（批量最多 100 个 IP）。
  * [IPinfo](https://ipinfo.io/) - 快速、准确且免费（每月最多 5 万次）的 IP 地址数据 API。提供地理定位、公司、运营商、IP 段、域名、滥用联系人等详情 API。所有付费 API 均可免费试用。
  * [IPLocate](https://www.iplocate.io) - IP 地理定位 API，每天最多 1,000 次免费请求。含代理/VPN/机房检测、ASN 数据、IP 归属公司等。IPLocate 还提供免费可下载的 IP 到国家、IP 到 ASN 数据库，支持 CSV 或 GeoIP 兼容的 MMDB 格式。
  * [IPTrace](https://iptrace.io) - 简单到极致的 API，为你的业务提供可靠实用的 IP 地理定位数据，每月 50,000 次免费查询。
  * [JSON IP](https://getjsonip.com) - 返回请求方客户端的公网 IP 地址。免费层无需注册。支持 CORS，可直接在浏览器中用客户端 JS 请求数据。适用于监控客户端和服务端 IP 变化的服务。请求次数不限。
  * [JSON to Table](https://jsontotable.org) - 将 JSON 转换为可交互表格，便于在线快速查看、编辑和分享。
  * [JSON2Video](https://json2video.com) - 视频编辑 API，以编程或无代码方式自动化制作视频营销和社交媒体视频。
  * [JSONing](https://jsoning.com/api/) - 从 JSON 对象创建假 REST API，可自定义 HTTP 状态码、响应头和响应体。
  * [Jsonpage](https://jsonpage.com/en/) - 法国及其他 13 个国家的企业数据 API（SIREN、SIRET、VAT 校验）。免费计划：每天 1,000 次请求，无需信用卡。
  * [Kardinal](https://kardinal.ai/) - 面向配送和现场服务车队的路径优化 API：支持时间窗、车辆容量等现实约束的多车辆路径规划，也可供 AI 智能体使用。免费层含 1,000 个永不过期的站点额度，无需信用卡。
  * [Labelixa](https://labelixa.com) - Zebra ZPL 标签渲染与校验 API 及浏览器查看器。免费层含匿名渲染额度和无水印条码生成，无需绑卡。
  * [LayerCall](https://www.layercall.com) - 一次调用即可对 IP、邮箱、手机号、域名或设备进行欺诈与信任评分，还支持 AI 智能体的授权和 Web Bot Auth 验证。每月 1,000 次免费查询，无需绑卡。
  * [LoginLlama](https://loginllama.app) - 登录安全 API，检测欺诈和可疑登录并通知你的客户。每月 1,000 次登录以内免费。
  * [Market Data API](https://www.marketdata.app) - 提供股票、期权、共同基金等的实时和历史金融数据。永久免费 API 层每天 100 次 API 请求，不收费。
  * [Maxim AI](https://getmaxim.ai/) - 模拟、评估和观测你的 AI 智能体。Maxim 是端到端评估与可观测性平台，帮助团队可靠地交付 AI 智能体，速度提升 5 倍以上。独立开发者和小团队（3 个席位）永久免费。
  * [microlink.io](https://microlink.io/) - 将任意网站转化为数据：元标签规范化、美观的链接预览、抓取能力或截图即服务。每天 50 次请求，天天免费。
  * [Mintlify](https://mintlify.com) - API 文档的现代标准。美观易维护的 UI 组件、应用内搜索和交互式演练场。1 名编辑者免费。
  * [MockAPI](https://www.mockapi.io/) - MockAPI 是一个简单工具，可快速模拟 API、生成自定义数据，并通过 RESTful 接口执行操作。MockAPI 定位为原型/测试/学习工具。免费 1 个项目、每项目 2 个资源。
  * [Mockerito](https://mockerito.com/) - 免费模拟 REST API 服务，提供 9 个领域的真实感数据（电商、金融、医疗、教育、招聘、社交媒体、股市、天气和航空）。无需强制注册、无 API key、请求不限。非常适合前端原型、API 测试、Web 开发学习与教学。
  * [Mockfly](https://www.mockfly.dev/) - Mockfly 是值得信赖的 API 模拟和特性开关管理开发工具。通过直观界面快速生成和控制模拟 API。免费层每天 500 次请求。
  * [Mocko.dev](https://mocko.dev/) - 免费代理你的 API，选择在云端模拟哪些端点并检查流量。加速你的开发和集成测试。
  * [Multi-Exit IP Address Checker](https://ip.alstra.ca/) - 免费简单的工具，通过多个节点检查你的出口 IP 地址，了解你的 IP 在不同全球区域和服务眼中的样子。适用于测试 Control D 等基于规则的 DNS 分流工具。
  * [NASdisks Drive Data API](https://www.nasdisks.com/data/) - 免费、无需 key、支持 CORS 的 API，提供 NAS HDD/SSD 规格、按型号的 CMR/SMR 分类，以及基于 Backblaze Drive Stats 的年化故障率。返回 JSON 或 CSV，CC BY 4.0 许可，无需注册。
  * [Network Data Labs](https://www.networkdatalabs.com) - IP 地理定位 API，带精度半径和置信度、ASN，以及 Tor、已知 VPN、隐私中继和机房信号。免费计划每天 1,000 次请求。
  * [News API](https://newsapi.org) - 用代码搜索全网新闻并获取 JSON 结果。开发者每天免费 100 次查询。文章有 24 小时延迟。
  * [nosocial Embed API](https://nosocial.eu/api-docs) - 面向开发者的免费 API，可在网站中嵌入 X、Instagram、TikTok、YouTube、Bluesky、Threads、Facebook、Telegram、Reddit 和 LinkedIn 的公开帖子。以 JSON 返回嵌入 HTML 和所需脚本。无 API key，无请求限制。
  * [OCR.Space](https://ocr.space/) - OCR API，解析图片和 PDF 文件并以 JSON 格式返回文本结果。每月 25,000 次请求免费，单文件限 1MB。
  * [Onyxcine PDF API](https://onyxcine.com/pdf) - 从 HTML、Markdown、URL 或 JSON 模板生成 PDF、截图和 OG 卡片。免费层每月 50 次渲染，可 2 倍结转，无需信用卡。
  * [OpenAPI3 Designer](https://openapidesigner.com/) - 免费可视化创建 OpenAPI 3 定义。
  * [OpenFingerprint](https://openfingerprint.com) - 开源浏览器指纹识别和注册滥用检查，含服务端。可自托管或使用托管 API。每月 500 个独立访客免费。
  * [Orshot](https://orshot.com) - 通过 API、n8n、Zapier 和 AI 智能体，从模板自动化生成视频、PDF 和图片。在可视化编辑器中设计模板（或从 Canva、Figma 导入），然后从数据源批量自动生成。免费计划每月 100 渲染积分。
  * [ogcut](https://ogcut.rjdp.space) - 从 URL 生成截图和 Open Graph 图片。每月 100 次渲染免费，命中缓存的重复请求不计费。
  * [Parseur](https://parseur.com) - 每月 20 页免费：从 PDF、邮件中提取数据。AI 驱动。完整 API 访问。
  * [PDF-API.io](https://pdf-api.io) - PDF 自动化 API，可视化模板编辑器或 HTML 转 PDF、动态数据集成，通过 API 渲染 PDF。免费计划含 1 个模板、每月 100 份 PDF。
  * [PDFBolt](https://pdfbolt.com) - 面向开发者、注重隐私的 PDF 生成 API。提供 Stripe 风格的文档，每月 500 次免费 PDF 转换。
  * [Pexafy](https://docs.pexafy.com) - 跨 9 个免费图库（Unsplash、Pexels、Pixabay、Kaboompics 等）的语义图片搜索 API，900 多万张照片统一为一套 JSON 模式，无需逐个对接。支持自然语言查询、以图搜图，按颜色、方向和许可过滤。读取端点 CORS 开放，可直接在浏览器中运行。免费计划每月 5,000 次 API 请求、1 个 key，无需应用审核。
  * [Pixela](https://pixe.la/) - 免费的每日记录数据库服务。所有操作均通过 API 完成。还可使用热力图和折线图可视化。
  * [PlanVortex](https://planvortex.com) - 发布 API：在你所有的社交网络（Instagram、Facebook、TikTok、YouTube、LinkedIn 等）发帖、定时发布、读取评论或私信。含 API、webhook 和供 AI 智能体使用的 MCP，以及 ChatGPT 插件。2 个关联账号永久免费，发帖和用户不限，含 API 访问，无需信用卡。
  * [PolyDoc](https://polydoc.tech) - HTML 转 PDF 和截图生成的 REST API。含模板、PDF/A 和 PDF/UA 输出，注重隐私等特性。免费计划每月 150 次转换。
  * [Posthook](https://posthook.io) - 将 webhook 安排在未来时间触发，自动重试、投递跟踪和失败告警。免费计划每月 1,000 个 webhook。
  * [Postman](https://postman.com) - 用 API 开发协作平台 Postman 简化工作流，更快地打造更好的 API。Postman 应用永久免费。Postman 云端功能也在一定限制内永久免费。
  * [PrefectCloud](https://www.prefect.io/cloud/) - 完整的数据流自动化平台。免费计划含 5 个已部署工作流、每月 500 分钟无服务器计算额度。
  * [Preset Cloud](https://preset.io/) - 托管的 Apache Superset 服务。最多 5 人的团队永久免费，含不限仪表盘和图表、无代码图表构建器和协作 SQL 编辑器。
  * [Publora](https://publora.com) - 发布 API：一次 HTTPS 调用即可向 10 个社交网络发帖或定时发布，也可由 AI 智能体通过 MCP 调用。永久免费：每月 15 篇帖子、3 个关联账号，除 X 外的所有网络。
  * [Reducto](https://reducto.ai) - 将任意非结构化文档（PDF、XLSX、JPG、PPTX 等）转化为结构化 JSON 数据。解析、提取数据、编辑 PDF 表单。免费层含 1.5 万免费积分，之后按量付费。
  * [Rendi](https://rendi.dev) - FFmpeg API：FFmpeg 的 REST API，在线运行 FFmpeg 而无需管理基础设施。免费层含每月处理额度，可用 4 vCPU。
  * [Revecto](https://revecto.dev) - HTML 转 PDF API。含每月 500 份 PDF、2 个模板。
  * [Rizamo](https://rizamo.com) - 社交媒体发布 API：通过 REST、webhook 或供 AI 智能体使用的 MCP 服务器，向 Instagram、Facebook、TikTok、Threads、YouTube 等定时发布内容，带评论收件箱和数据分析。2 个关联账号永久免费，发帖不限，全功能包含，无需信用卡。
  * [ROIC.ai](https://www.roic.ai/) - 金融数据 API：6.8 万多家公司的利润表、资产负债表、现金流量表，以及财报电话会议记录（含音频和幻灯片）。免费层：每分钟 5 次请求、2 年历史数据，无需信用卡。
  * [Simplescraper](https://simplescraper.io) - 每次操作后触发你的 webhook。免费计划含 100 个云抓取积分。
  * [Geekflare API](https://geekflare.com/api/) - Geekflare API 可将网站抓取为 Markdown、截图、执行 TLS 扫描和 DNS 查询、测试加载时间等。免费计划每月 500 API 积分（如 500 次 DNS 查询、250 次网页抓取或 100 次截图）。见[积分换算](https://docs.geekflare.com/api/api-credit-mapping)。
  * [SmartParse](https://smartparse.io) - SmartParse 是数据迁移和 CSV 转 API 平台，提供省时省钱的开发者工具。免费层每月 300 处理单元，含浏览器上传、数据隔离、熔断器和作业告警。
  * [Sofodata](https://www.sofodata.com/) - 从 CSV 文件创建安全的 RESTful API。上传 CSV 文件即可通过其 API 即时访问数据，加速应用开发。免费计划含 2 个 API、每月 2,500 次 API 调用。无需信用卡。
  * [Svix](https://www.svix.com/) - Webhook 即服务。每月免费发送最多 50,000 条消息。
  * [Tavily AI](https://tavily.com/) - 在线搜索 API，快速获取洞察和全面研究，可组织整理研究结果。免费层每月 1000 次请求，无需信用卡。
  * [TemplateFox](https://templatefox.com) - PDF 生成 API，带可视化模板编辑器、动态数据合并和 7 种语言的 SDK。免费计划每月 60 份 PDF、3 个模板。
  * [The IP API](https://theipapi.com/) - IP 地理定位 API，每天 1000 次免费请求。提供 IP 地址的位置信息，包括国家、城市、地区等。
  * [TimeLogic API](https://timelogicapi.com) - 世界时间与时区 API，JSON 响应带加密签名，可验证时间未被篡改。按时区、IP 地址或坐标获取当前时间，时区间转换，查询夏令时变化，进行工作日日期计算。为曾使用 worldtimeapi.org 的应用提供 WorldTimeAPI 兼容端点。免费计划所有端点每月 10,000 次请求。
  * [timezone.io](https://www.timezone.io/docs/worldtimeapi) - 任意时区或 IP 地址的当前时间、UTC 偏移和夏令时，兼容已关停的 WorldTimeAPI（客户端只需更换主机）。免费，无需 API key 或注册，每 IP 每分钟 60 次请求，支持 HTTPS 或纯 HTTP。
  * [TinyMCE](https://www.tiny.cloud) - 富文本编辑 API。核心功能免费且不限量使用。
  * [Tomorrow.io Weather API](https://www.tomorrow.io/weather-api/) - 提供免费天气 API 计划。提供准确、及时的全球天气预报、历史数据和天气监测方案。
  * [TradingCalendars](https://tradingcalendars.com) - 提供市场节假日 API 免费计划（每天 10 次 API 调用，无需绑卡）。面向金融科技和市场基础设施的外汇、银行、支付系统和交易所日历——一个 API 即可获取每个交易所的实时开市、半日市或休市状态。
  * [Treblle](https://www.treblle.com) - Treblle 帮助团队构建、交付和治理 API。提供高级 API 日志聚合、可观测性、文档和调试。所有功能免费，但免费层每月最多 25 万次请求。
  * [Trophy](https://trophy.so) - Trophy 是消费级应用的游戏化层。使用预置 API 和开源 UI 组件，快速上线成就、连胜、积分、排行榜等功能。月活跃用户 1,000 以内免费。
  * [UniRateAPI](https://unirateapi.com) - 590 多种货币和加密货币的实时汇率。免费计划 API 调用不限，非常适合开发者和金融应用。
  * [URLpipe](https://urlpipe.dev) - 读取 JavaScript 执行后的任意页面：Markdown、截图、元数据、控制台错误和 Lighthouse 审计。每月 1000 积分免费。
  * [vatcheckapi.com](https://vatcheckapi.com) - 简单免费的 VAT 税号验证 API。每月 150 次免费验证。
  * [vatnode](https://vatnode.dev) - 欧盟 VAT 税号验证 REST API，支持 VIES 和各国税务登记回退，返回官方 VIES 查询编号用于审计记录。免费层每月 100 次验证，无需信用卡。
  * [VPNDetection](https://vpndetection.io) - 任意 IP 地址的 VPN、代理和机房检测 API。免费计划返回 VPN、Tor 和中继标志、国家和 ASN，无需 API key、注册，无月度上限。
  * [WeatherXu](https://weatherxu.com/) - 通过 API 提供全球天气数据，包括实况、逐小时和逐日预报及天气预警。集成 AI 模型和机器学习系统，分析并融合多个天气模型以提升预报精度。免费层每月 10,000 次 API 调用。
  * [Webhooker](https://webhooker.eu/) - 托管在德国的 Webhook 网关。签名验证、重试、死信队列和重放。免费计划：每月 10,000 个事件。
  * [WebScraping.AI](https://webscraping.ai) - 简单的网页抓取 API，内置解析、Chrome 渲染和代理。每月 2000 次免费 API 调用。
  * [What Is My IP](https://whatismyip.help) - 免费服务，通过 API 查询你的公网 IPv4 和 IPv6 地址及相关请求数据，支持多种输出格式，适用于自动化、脚本和网络排障。
  * [What The Diff](https://whatthediff.ai) - AI 驱动的代码评审助手。免费计划每月限 25,000 token（约 10 个 PR）。
  * [Worklittle](https://docs.worklittle.com) - 覆盖 750 多万条在招职位的 Jobs API 和 MCP 服务器：搜索、职位详情、公司搜索、平均薪资和市场统计。免费，无需绑卡。个人 key 每月免费获得 1,000 条搜索结果、10,000 次职位详情调用和 100 次统计调用。
  * [XFlux](https://www.xfluxapi.com) - X/Twitter 读取 REST API（个人资料、搜索、时间线）及账号监控。免费层：每月 1,000 次 API 调用、1 个监控、即时发放 API key。HTTP webhook 为付费功能，19 美元/月起。
  * [wolfram.com](https://wolfram.com/language/) - 云端内置的知识型算法。
  * [wrapapi.com](https://wrapapi.com/) - 将任意网站变成参数化 API。每月 3 万次 API 调用。
  * [Zipcodebase](https://zipcodebase.com) - 免费邮编 API，访问全球邮政编码数据。每月 5,000 次免费请求。
  * [Zuplo](https://zuplo.com/) - 免费 API 管理平台，设计、构建并将 API 部署到边缘。几分钟内为任意 API 添加 API Key 认证、速率限制、开发者文档和变现能力。原生支持 OpenAPI，可用 Web 标准 API 和 TypeScript 完全编程。免费计划最多 10 个项目、不限生产边缘环境、每月 100 万次请求、10GB 出站流量。
  * [Metashot](https://metashot.io) — Open Graph（OG）社交预览图生成 API。通过 URL 参数为 Twitter、LinkedIn 和 Facebook 生成动态 1200×630 图片，在 Cloudflare Workers 上边缘缓存。免费层：每月 1,000 次渲染。付费计划 12 美元/月起。
  * [Tinyfish](https://www.tinyfish.ai) - 免费的网页搜索和抓取 API，有速率限制。

**[⬆️ 返回目录](#目录)**

## 制品仓库

  * [Gemfury](https://gemfury.com) - Maven、PyPi、NPM、Go Module、Nuget、APT 和 RPM 仓库的私有/公共制品仓库。公共项目免费。
  * [jitpack.io](https://jitpack.io/) - 面向 GitHub 上 JVM 和 Android 项目的 Maven 仓库，公共项目免费。
  * [paperspace](https://www.paperspace.com/) - 构建和扩展 AI 模型，开发、训练和部署 AI 应用。免费计划：公共项目、5GB 存储、基础实例。
  * [Ravenstash](https://ravenstash.com) - PyPI、npm、Maven、Docker 镜像和 Helm chart 的私有注册表，带受保护镜像，可拦截已知恶意软件并暂缓全新的公共发布。免费计划：1 个仓库、1GB 存储、每月 5,000 次制品读取，个人开发者带宽不限。
  * [RepoFlow](https://repoflow.io) - RepoFlow 简化包管理，支持 npm、PyPI、Docker、Go、Helm 等。云端免费试用：10GB 存储、10GB 带宽、100 个包、不限用户；也可自托管（仅限个人用途）。
  * [RepoForge](https://repoforge.io) - Python、Debian、NPM 包和 Docker 注册表的私有云托管仓库。开源/公共项目免费。
  * [repsy.io](https://repsy.io) - 1GB 免费私有/公共 Maven 仓库。

**[⬆️ 返回目录](#目录)**

## 团队协作工具

  * [3Cols](https://3cols.com/) - 免费的云端代码片段管理器，适用于个人和协作代码。
  * [BookmarkOS.com](https://bookmarkos.com) - 免费的一体化书签管理器、标签页管理器和任务管理器，置于可自定义的在线桌面中，支持文件夹协作。
  * [Braid](https://www.braidchat.com/) - 为团队设计的聊天应用。公开访问群组免费，不限用户、历史记录和集成。另提供可自托管的开源版本。
  * [Calendly](https://calendly.com) - Calendly 是用于对接和安排会议的工具。免费计划每用户可连接 1 个日历，会议场次不限。另提供桌面和移动应用。
  * [cally.com](https://cally.com/) - 为会议找到最合适的时间和日期。简单易用，大小团体都适用。
  * [cDox](https://cdox.ca) - 托管在加拿大的私密文档编辑器。撰写、排版、协作并发布文档，附带简洁的公开链接。数据绝不用于 AI 训练。免费计划含 50MB 存储、最多 3 个公开链接，可导出 PDF、Word 和 Markdown。
  * [Chanty.com](https://chanty.com/) - Chanty 是 Slack 的另一个替代品。小团队（最多 10 人）永久免费，含不限公共/私有会话、可搜索历史、不限 1:1 语音通话、不限语音消息、10 个集成，每团队 20GB 存储。
  * [DevToolLab](https://devtoollab.com) - 在线开发者工具，所有基础工具免费使用，每个工具可自动保存 1 条记录，标准处理速度，社区支持。
  * [Dexio](https://dexio.wiki) - 供你所有 AI 智能体读写的共享 wiki，让每个智能体从相同上下文出发，你也能看到它们知道什么。页面和智能体不限，单用户免费。
  * [Discord](https://discord.com/) - 公共/私有房间聊天。支持 Markdown 文本、语音、视频和屏幕共享。不限用户免费。
  * [Dubble](https://dubble.so/) - 免费的分步指南创建器。截图、记录流程并与团队协作。还支持异步录屏。
  * [Duckly](https://duckly.com/) - 与团队实时交流和协作。IDE 结对编程、终端共享、语音、视频和屏幕共享。小团队免费。
  * [element.io](https://element.io/) - 基于 Matrix 构建的去中心化开源通信工具。群聊、私信、加密文件传输、语音和视频聊天，易于与其他服务集成。
  * [Enchant](https://www.enchant.com) - 全渠道客户沟通平台。免费层含聊天小部件、邮件简报、link-in-bio 主页等。
  * [evernote.com](https://evernote.com/) - 信息整理工具。分享笔记并与他人协作
  * [Fibery](https://fibery.com/) - 互联工作区平台。单用户免费，最多 2GB 磁盘空间。
  * [Fibo](https://fibo.dev) - 面向敏捷团队的免费在线实时 Scrum 扑克工具，不限成员估算故事点，让规划更快。
  * [Fizzy](https://www.fizzy.do/) - 基于看板的项目管理与 Issue 跟踪平台。创建公开看板、设置 webhook、使用卡片盖章，不限用户跟踪——1000 个条目以内免费。
  * [flat.social](https://flat.social) - 用于团队会议和欢乐时光社交的可交互自定义空间。会议不限，最多 8 个并发用户免费。
  * [flock.com](https://flock.com) - 让团队沟通更快的方式。消息、频道、用户、应用和集成均免费不限
  * [GhostChat](https://ghostchat.dev) - 隐私优先的网站在线客服小部件（约 15KB，无 Cookie、无跟踪）。免费计划含 1 个站点、不限消息、内置 AI 聊天机器人（每月 25 条回复）、30 天历史、Gmail 会话 threading、快捷回复和推送通知。无需信用卡。
  * [GitBook](https://www.gitbook.com/) - 沉淀和记录技术知识的平台——从产品文档到内部知识库和 API。个人开发者免费。
  * [GitDailies](https://gitdailies.com) - 团队在 GitHub 上 Commit 和 Pull Request 活动的每日报告。含 Push 可视化、同伴认可系统和自定义告警构建器。免费层不限用户、3 个仓库、3 个告警配置。
  * [gitter.im](https://gitter.im/) - 为 GitHub 而生的聊天。不限公共和私有房间，最多 25 人的团队免费
  * [gokanban.io](https://gokanban.io) - 基于语法、无需注册的看板，即开即用。免费无限制。
  * [Hackmd.io](https://hackmd.io/) - Markdown 文档/文件的实时协作与写作工具。类似 Google Docs，但面向 Markdown 文件。"笔记"数量免费不限，但私有笔记和模板的协作者（受邀者）数量[会受限](https://hackmd.io/pricing)。
  * [Huly](https://huly.io/) - 一体化项目管理平台（Linear、Jira、Slack、Notion、Motion 的替代品）——不限用户，每工作区 10GB 存储、10GB 视频（音频）流量。
  * [Keybase](https://keybase.io/) - Keybase 是 Slack 的自由开源替代品；从家庭到社区再到公司，它守护每个人的聊天和文件安全。
  * [Knocket](https://trtc.io/solutions/knocket) - 面向独立开发者和小团队的永久免费联系层：网站和移动应用的在线客服小部件（iOS/Android/Flutter/React Native 通过 WebView）、可分享的联系页（Linktree 风格，含社交账号、预约链接和博客），以及统一的 Telegram/邮件收件箱。可直接从 Telegram 回复（无需仪表盘）。会议排期、多语言、明暗主题。配套开源 AI 自动回复智能体。无广告、无席位限制。
  * [Linkinize](https://linkinize.com) - 面向团队的书签管理器，支持标签、多工作区和协作。免费计划含 4 个工作区、10 名团队成员。
  * [Lockitbot](https://www.lockitbot.com/) - 在 Slack 中预订和锁定共享资源，如会议室、开发环境、服务器等。最多 2 个资源免费
  * [meet.jit.si](https://meet.jit.si/) - 一键视频对话和屏幕共享，免费
  * [MergeMe](https://mergeme.dev/) - MergeMe 将 GitHub/GitLab 的 PR/MR 以一张持续更新的卡片直接带入 Slack。附带 CI 状态、镜像评论、@提及、提醒等。最多 5 名开发者和 1 个频道映射的团队免费。
  * [Miro](https://miro.com/) - 可扩展、安全、跨设备、企业级的协作白板，面向分布式团队。提供免费增值计划。
  * [Notion](https://www.notion.com/) - Notion 是支持 Markdown 的笔记与协作应用，整合任务、wiki 和数据库。官方将其定位为集笔记、项目管理和任务管理于一体的工作区。除跨平台应用外，也可通过大多数浏览器访问。
  * [Nuclino](https://www.nuclino.com) - 轻量协作 wiki，承载团队的全部知识、文档和笔记。免费计划含全部核心功能、最多 50 个条目、5GB 存储。
  * [OnlineInterview.io](https://onlineinterview.io/) - 免费代码面试平台，内置视频聊天、画板和在线代码编辑器，可在浏览器中编译运行代码。一键创建远程面试房间。
  * [paste.sh](https://paste.sh/) - 基于 JavaScript 和加密的简单粘贴站点。
  * [Pastefy](https://pastefy.app/) - 美观简洁的 Pastebin，可选客户端加密、多标签粘贴、API、高亮编辑器等。
  * [Pendulums](https://pendulums.io/) - Pendulums 是免费的时间跟踪工具，以易用的界面和有价值的统计帮你更好地管理时间。
  * [Pin Feed](https://pinfeed.io/) - Pin Feed 是网站反馈工具，可在客户的线上网站上直接评论。最多 3 个项目免费，500MB 存储。客户无需账号即可留下反馈。
  * [Proton Pass](https://proton.me/pass) - 密码管理器，内置邮箱别名、2FA 验证器、共享和通行密钥。提供 Web、浏览器扩展、移动应用和桌面端。
  * [Pullflow](https://pullflow.com) - Pullflow 提供 AI 增强的代码评审协作平台，打通 GitHub、Slack 和 VS Code。
  * [Pumble](https://pumble.com) - 免费团队聊天应用。不限用户和消息历史，永久免费。
  * [Raindrop.io](https://raindrop.io) - 私密安全的书签应用，支持 macOS、Windows、Android、iOS 和 Web。书签和协作免费不限。
  * [Reezn.io](https://reezn.io/) - 面向团队的规格驱动开发工作流：把评审左移，让问题在写代码之前就被发现，而不是堆积到代码评审阶段。随进展构建业务知识图谱，供 AI 智能体用于后续功能。免费计划：3 个席位、1 个项目、每月 5 个功能。
  * [Stoat](https://stoat.chat/) - 尊重隐私的 [Discord](https://discord.com/) 开源替代品。Discord 的大多数专有功能在这里免费。Stoat 是安全快速的一体化应用，100% 免费，所有功能免费。与大多数主流聊天应用不同，它还支持（官方和非官方）插件。
  * [Rocket.Chat](https://rocket.chat/) - 开源通信平台，具备全渠道功能、Matrix 联邦、与其他应用桥接、不限消息和完整消息历史。
  * [ruttl.com](https://ruttl.com/) - 最好的一体化反馈工具，收集数字反馈并评审网站、PDF 和图片。
  * [浏览器屏幕共享](https://screensharing.net) - 免费屏幕共享工具，直接在浏览器中与协作者共享屏幕，无需下载或注册。免费。
  * [seafile.com](https://www.seafile.com/) - 私有或云存储、文件共享、同步、讨论。云版本仅 1GB
  * [Sharry](https://sharry.live/) - 通过浏览器共享屏幕，无需下载安装。适用于结对编程、演示或远程支持。免费层：无需账号、5 分钟会话、1 名观看者。
  * [SiteDots](https://sitedots.com/) - 直接在网站上为网站项目分享反馈，无需模拟、画布或变通方案。免费层功能完整。
  * [Slab](https://slab.com/) - 面向团队的现代知识管理服务。最多 10 个用户免费。
  * [slack.com](https://slack.com/) - 不限用户免费，部分功能受限
  * [specgit](https://specgit.com/) - 带实时协作房间的可视化编辑器，让整个团队及其智能体在 GitHub 代码旁撰写文档、规格和看板，跨浏览器、Obsidian 和 MCP。通过提交、评审线程和合并，将编辑、行内评论、审批和发布与 GitHub 原生工作方式对接，只保存你改动的部分。1 个仓库免费，协作者不限，实时编辑和草稿提交，另加每周 5 次发布到 main。
  * [StatusPile](https://www.statuspile.com/) - 状态页的状态页。可以跟踪你上游供应商的状态页吗？
  * [Stickies](https://stickies.app/) - 用于头脑风暴、内容策展和笔记的可视化协作应用。最多 3 面墙免费，不限用户，1GB 存储。
  * [MeetBackdrops](https://meetbackdrops.com) - 用于 Zoom、Microsoft Teams 和 Google Meet 视频通话的免费高清虚拟背景。1,000 多个工作室设计的环境，无需注册。
  * [talky.io](https://talky.io/) - 免费群组视频聊天。匿名。点对点。无需插件、注册或付费
  * [Teamcamp](https://www.teamcamp.app) - 面向软件开发公司的一体化项目管理应用。
  * [Teamhood](https://teamhood.com/) - 免费的项目、任务和 Issue 跟踪软件。支持带泳道的看板和完整 Scrum 实现。内置时间跟踪。5 个用户、3 个项目组合以内免费。
  * [Teamplify](https://teamplify.com) - 用团队分析和智能每日站会改进团队开发流程。含面向远程优先团队的全功能休假管理。最多 5 人的小团队免费。
  * [TeamSort](https://teamsort.world) - 免费工具，对共享列表投票并共同排序。几秒创建排序选择投票——无需注册。
  * [Telegram](https://telegram.org/) - Telegram 面向所有想要快速可靠消息和通话的人。商业用户和小团队会喜欢大群组、用户名、桌面应用和强大的文件共享选项。
  * [Tencent RTC](https://trtc.io/) - 腾讯实时通信（TRTC）提供群组音视频通话方案。首年每月 10,000 分钟免费。
  * [TimeCamp](https://www.timecamp.com/) - 不限用户的免费时间跟踪软件。轻松集成 Jira、Trello、Asana 等项目管理工具。
  * [tldraw.com](https://tldraw.com) - 免费开源的白板和绘图工具，带智能箭头、吸附、便利贴和 SVG 导出功能。多人模式支持协作编辑。另有免费官方 VS Code 扩展。
  * [transfernow](https://www.transfernow.net/) - 最简单、最快、最安全的文件传输与分享界面。无需强制订阅即可发送照片、视频和其他大文件。
  * [twist.com](https://twist.com) - 对异步友好的团队沟通应用，让对话保持有序、紧扣主题。提供免费和不限量计划。符合条件的团队可享折扣。
  * [userforge.com](https://userforge.com/) - 互联的在线用户画像、用户故事和上下文映射。帮助设计与开发保持同步，最多 3 个画像和 2 名协作者免费。
  * [UserNote](https://getusernote.com/) - 用户反馈工具，收集最想要的功能，免费支持最多 50 个功能想法和不限投票。
  * [Visual Debug](https://visualdebug.com) - 可视化反馈工具，改善客户与开发者的沟通
  * [Webex](https://www.webex.com/) - 视频会议，免费计划每场会议 40 分钟、100 名参会者。
  * [Webvizio](https://webvizio.com) - 网站反馈工具、网站评审软件和 Bug 报告工具，直接在线上网站、Web 应用、图片、PDF 和设计文件上处理任务，简化 Web 开发协作。
  * [whereby.com](https://whereby.com/) - 一键视频对话，免费（前身为 appear.in）
  * [windmill.dev](https://windmill.dev/) - Windmill 是开源开发者平台，用极少的 Python 和 TypeScript 脚本快速构建生产级多步自动化和内部应用。免费用户最多可创建并加入 3 个非高级工作区。
  * [wistia.com](https://wistia.com/) - 视频托管，带观看者分析、高清视频分发和营销工具，帮你了解访客，25 个视频，Wistia 品牌播放器
  * [wormhol.org](https://www.wormhol.org/) - 简单直接的文件分享服务。分享最大 5GB 的不限数量文件，接收方数量不限。
  * [Wormhole](https://wormhole.app/) - 端到端加密分享最大 5GB 的文件，保留最多 24 小时。超过 5GB 的文件使用点对点传输直接发送。
  * [zoom](https://zoom.com/) - 提供安全的视频和网络会议附加组件。免费计划限 40 分钟。
  * [Zulip](https://zulip.com/) - 实时聊天，采用独特的类邮件线程模型。免费计划含 10,000 条可搜索历史消息和最多 5GB 文件存储。另提供可自托管的开源版本。
  * [RightFeature](https://rightfeature.com/) - 轻松收集客户反馈，把客户反馈变成产品路线图。收集、排序并交付真正对用户重要的功能。

**[⬆️ 返回目录](#目录)**

## CMS内容管理系统

  * [Contentful](https://www.contentful.com/) - 无头 CMS。云端内容管理和分发 API。含 1 个免费社区空间，包括 5 个用户、2.5 万条记录、48 种内容类型、2 个语言环境。
  * [Cosmic](https://www.cosmicjs.com/) - 无头 CMS 和 API 工具包。面向开发者的免费个人计划。
  * [Crystallize](https://crystallize.com) - 支持电商的无头 PIM。内置 GraphQL API。免费版含不限用户、1000 个目录条目、每月 5GB 带宽和每月 2.5 万次 API 调用。
  * [DatoCMS](https://www.datocms.com/) - 为小项目提供免费层。DatoCMS 是基于 GraphQL 的 CMS。低层级每月 10 万次调用。
  * [Hygraph](https://hygraph.com/) - 为小项目提供免费层。GraphQL 优先的 API。告别传统方案，转向 GraphQL 原生无头 CMS——以 API 优先交付全渠道内容。
  * [Prismic](https://www.prismic.io/) - 无头 CMS。内容管理界面配全托管、可扩展的 API。社区计划为单用户提供不限 API 调用、文档、自定义类型、资源和语言环境。满足你下一个项目所需的一切。开放内容/开源项目可享更大的免费计划。
  * [Sanity.io](https://www.sanity.io/) - 结构化内容平台，带开源编辑环境和实时托管数据存储。项目不限。每个项目免费含不限管理员用户、3 个非管理员用户、2 个数据集、50 万次 API CDN 请求、10GB 带宽和 5GB 资源。
  * [Squidex](https://squidex.io/) - 为小项目提供免费层。API/GraphQL 优先。开源，基于事件溯源（自动为每次变更留版本）。
  * [Storyblok](https://www.storyblok.com) - 面向开发者和营销人员的无头 CMS，兼容所有现代框架。社区（免费）层含管理 API、可视化编辑器、10 个数据源、自定义字段类型、国际化（不限语言/语言环境）、资源管理器（最多 2500 个资源）、图片优化服务、搜索查询、Webhook，另含每月 250GB 流量。
  * [TinaCMS](https://tina.io/) - Forestry.io 的替代者。基于 Git 的开源无头 CMS，支持 Markdown、MDX 和 JSON。基础版免费，可用 2 个用户。
  * [WPJack](https://wpjack.com) - 5 分钟内在任意云上搭建 WordPress！免费层含 1 台服务器、2 个站点、免费 SSL 证书和不限 cron 作业。无时限、无到期——你的网站你做主。

**[⬆️ 返回目录](#目录)**

## 代码生成

* [Appinvento](https://appinvento.io/) - 免费无代码应用构建器。可完整访问自动生成的后端源代码，API 和路由不限。免费计划含 3 个项目、5 张表。
* [DhiWise](https://www.dhiwise.com/) - 将 Figma 设计转化为动态 Flutter 和 React 应用。其代码生成技术旨在优化构建生产级移动和 Web 体验的工作流。
* [Metalama](https://www.postsharp.net/metalama) - C# 专用工具，在编译期即时生成样板代码，保持源代码整洁。开源项目免费；商业友好的免费层最多含 3 个切面。
* [Supermaven](https://www.supermaven.com/) - 高速 AI 代码补全插件，支持 VS Code、JetBrains 和 Neovim。免费层提供不限行内补全，主打超低延迟。
* [v0](https://v0.app/) - Vercel 出品，v0 使用 shadcn/ui 和 Tailwind CSS 生成可直接复制粘贴的 React 代码。免费计划每天 7 条消息，含设计模式和 GitHub 同步。

**[⬆️ 返回目录](#目录)**

## 代码质量

  * [beanstalkapp.com](https://beanstalkapp.com/) - 编写、评审和部署代码的完整工作流，免费账号含 1 个用户、1 个仓库、100MB 存储
  * [codacy.com](https://www.codacy.com/) - PHP、Python、Ruby、Java、JavaScript、Scala、CSS 和 CoffeeScript 的自动化代码评审，不限公共和私有仓库免费
  * [Codeac.io](https://www.codeac.io/infrastructure-as-code.html?ref=free-for-dev) - 面向 DevOps 的自动化基础设施即代码评审工具，集成 GitHub、Bitbucket 和 GitLab（含自托管）。除标准语言外，还分析 Ansible、Terraform、CloudFormation、Kubernetes 等。（开源免费）
  * [codecov.io](https://codecov.io/) - 代码覆盖率工具（SaaS），开源免费，另含 1 个免费私有仓库
  * [CodeFactor](https://www.codefactor.io) - Git 自动化代码评审。免费版含不限用户、公共仓库和 1 个私有仓库。
  * [CodePeel](https://www.codepeel.com) - GitHub Pull Request 自动化代码评审，发现 Bug 并自动开修复 PR。不限公共和私有仓库永久免费（每月 30 次评审）。
  * [coderabbit.ai](https://coderabbit.ai) - AI 驱动的代码评审工具，集成 GitHub/GitLab。免费层含每小时 200 个文件、每小时 3 次评审、每小时 50 次对话。开源项目永久免费。
  * [CodSpeed](https://codspeed.io) - 在 CI 流水线中自动化性能跟踪。凭借精确一致的指标，在部署前捕获性能回退。开源项目永久免费。
  * [coveralls.io](https://coveralls.io/) - 展示测试覆盖率报告，开源免费
  * [deepscan.io](https://deepscan.io) - 高级静态分析，自动发现 JavaScript 代码中的运行时错误，开源免费
  * [DeepSource](https://deepsource.com/) - DeepSource 持续分析源代码变更，发现并修复安全、性能、反模式、Bug 风险、文档和风格类问题。原生集成 GitHub、GitLab 和 Bitbucket。
  * [DiffText](https://difftext.com) - 即时找出两段代码的差异。完全免费。
  * [eversql.com](https://www.eversql.com/) - EverSQL——排名第一的数据库优化平台。自动获得数据库和 SQL 查询的关键洞察。
  * [gerrithub.io](https://review.gerrithub.io/) - 为 GitHub 仓库免费提供 Gerrit 代码评审
  * [goreportcard.com](https://goreportcard.com/) - Go 项目代码质量报告，开源免费
  * [gtmetrix.com](https://gtmetrix.com/) - 网站优化报告与详尽建议
  * [HeyDeer](https://heydeer.ai/) - GitHub Pull Request 的 AI 代码评审。免费计划首月 1,000 积分，之后每月 300 积分，含私有仓库。公共仓库评审在合理使用范围内免费。无需信用卡。
  * [holistic.dev](https://holistic.dev/) - 排名第一的 PostgreSQL 优化静态代码分析器。自动检测数据库性能、安全和架构问题的服务
  * [houndci.com](https://houndci.com/) - 在 GitHub 提交上评论代码质量，开源免费
  * [proofline.sh](https://proofline.sh/) - GitHub Pull Request 的 AI 代码评审，连接部署环境后可做基础设施感知检查。公开仓库永久免费；私有仓库自带 key（BYOK）则无需订阅。
  * [prquorum.com](https://prquorum.com) - AI 代码评审 GitHub 应用，2 个仓库每月 50 次评审免费
  * [reviewable.io](https://reviewable.io/) - GitHub 仓库代码评审，公共或个人仓库免费。
  * [scan.coverity.com](https://scan.coverity.com/) - Java、C/C++、C# 和 JavaScript 静态代码分析，开源免费
  * [scrutinizer-ci.com](https://scrutinizer-ci.com/) - 持续检查平台，开源免费
  * [semanticdiff.com](https://app.semanticdiff.com/) - 感知编程语言的 GitHub Pull Request 和提交 diff，公共仓库免费
  * [shields.io](https://shields.io) - 开源项目的质量元数据徽章
  * [SonarQube Cloud](https://sonarsource.com) - Java、JavaScript、C/C++、C#、VB.NET、PHP、Objective-C、Swift、Python、Groovy 等更多语言的自动化源代码分析，开源免费
* [tomosu.ai](https://tomosu.ai/) - 为仓库或 Pull Request 打出 0-100 的生产可靠性指数，附修复建议和合并结论。1 个仓库（公共或私有）免费，支持 VS Code/Cursor 插件、Web 扫描和 GitHub App PR 评论。

**[⬆️ 返回目录](#目录)**

## 代码搜索与浏览

  * [CodeKeep](https://codekeep.io) - 代码片段版的 Google Keep。组织、发现和分享代码片段，带预设模板的强大代码截图工具和链接功能。
  * [libraries.io](https://libraries.io/) - 覆盖 32 种包管理器的搜索和依赖更新通知，开源免费
  * [Namae](https://namae.dev/) - 在 GitHub、GitLab、Heroku、Netlify 等众多网站上搜索你的项目名是否可用。
  * [tickgit.com](https://www.tickgit.com/) - 找出 `TODO` 注释（及其他标记），识别值得回头改进的代码区域。

**[⬆️ 返回目录](#目录)**

## CI与CD

  * [appcircle.io](https://appcircle.io) - 企业级移动 DevOps 平台，自动化移动应用的构建、测试和商店发布，让发布周期更快更高效。免费：单次构建最长 30 分钟、每月 20 次构建、1 个并发构建。
  * [appveyor.com](https://www.appveyor.com/) - 面向 Windows 的 CD 服务，开源免费
  * [bitrise.io](https://www.bitrise.io/) - 面向移动应用（原生或混合）的 CI/CD。每月 200 次免费构建、10 分钟构建时长、2 名团队成员。开源项目可享 45 分钟构建时长、+1 并发和不限团队规模。
  * [Buildkite](https://buildkite.com) - CI 流水线，3 个用户、每月 5000 作业分钟免费。Test Analytics 免费
    开发者层含每月 10 万次测试执行，开源项目有更多免费额度。
  * [BuildPulse](https://buildpulse.io/products/runners) - 更快的 GitHub Actions、CircleCI 和 Semaphore 运行器。每月 3,000 分钟免费，无需信用卡。
  * [bytebase.com](https://www.bytebase.com/) - 数据库 CI/CD 与 DevOps。20 个用户、10 个数据库实例以内免费
  * [CircleCI](https://circleci.com/) - 全面的免费计划，为 GitHub、GitLab 和 BitBucket 仓库提供全功能托管 CI/CD 服务。多种资源规格，Docker、Windows、Mac OS、ARM 执行器、本地运行器、测试拆分、Docker 层缓存等高级 CI/CD 功能。免费每月最多 6000 分钟执行时长、不限协作者、私有项目 30 个并行作业，开源项目最多 80,000 免费构建分钟。
  * [cirun.io](https://cirun.io) - 公共 GitHub 仓库免费
  * [codemagic.io](https://codemagic.io/) - 每月 500 构建分钟免费
  * [deployhq.com](https://www.deployhq.com/) - 1 个项目，每天 10 次部署（每月 30 构建分钟）
  * [LocalOps](https://localops.co/) - 30 分钟内将应用部署到 AWS/GCP/Azure。在任意云上搭建标准化应用环境，内置持续部署自动化和高级可观测性。免费计划允许 1 个用户、1 个应用环境。
  * [Make](https://www.make.com/en) - 工作流自动化工具，通过 UI 连接应用并自动化工作流。支持众多应用和最流行的 API。公共 GitHub 仓库免费，免费层含 100MB、1000 次操作、最小间隔 15 分钟。
  * [Mergify](https://mergify.com) - GitHub 的工作流自动化和合并队列——公共 GitHub 仓库免费
  * [Nx Cloud](https://nx.dev/ci) - Nx Cloud 通过远程缓存、跨机器任务分发甚至 e2e 测试自动拆分等功能，加速 CI 上的 monorepo。免费计划最多 30 名贡献者，含慷慨的 15 万积分。
  * [RunMyJob](https://runmyjob.io) - 用实时扩容的 Spike 实例更智能地运行 GitHub Actions 和 GitLab CI 流水线。免费层含 400 vCPU-分钟、800 GB-分钟、10 个并发作业，高性能运行器（每作业 12 vCPU、32GB 内存）。
  * [Shipfox](https://www.shipfox.io/) - 让你的 GitHub Actions 快 2 倍，每月 3,000 构建分钟免费。
  * [Spacelift](https://spacelift.io/) - 基础设施即代码管理平台。免费计划特性：IaC 协作、Terraform 模块注册表、ChatOps 集成、基于 Open Policy Agent 的持续资源合规、SAML 2.0 SSO，以及公共 worker 池访问：每月最多 200 分钟
  * [Terramate](https://terramate.io/) - Terramate 是面向 Terraform、OpenTofu、Terragrunt 等基础设施即代码（IaC）工具的编排与管理平台。最多 2 个用户免费，含全部功能。
  * [Stategraph](https://stategraph.com) - GitOps 优先的 Terraform 自动化，Pull Request 驱动的工作流，通过自托管运行器实现项目隔离，分层运行保证操作顺序。最多 3 个用户免费。
  * [Trigger.dev](https://trigger.dev) - 开源后台作业与 AI 智能体平台，持久任务、无超时、实时。免费计划含每月 5 美元计算额度、20 个并发运行、不限任务、5 名团队成员、10 个定时任务、1 天日志保留。

**[⬆️ 返回目录](#目录)**

## 测试

  * [Appetize](https://appetize.io) - 在基于云的 Android 手机/平板模拟器和 iPhone/iPad 模拟器上，直接在浏览器中测试你的 Android 和 iOS 应用。免费层含 2 个并发会话、每月 30 分钟使用时长。应用大小不限。
  * [Argos](https://argos-ci.com) - 面向开发者的开源视觉测试。项目不限，每月 5,000 张截图。开源项目免费。
  * [Bencher](https://bencher.dev/) - 持续基准测试工具套件，捕获 CI 性能回退。所有公共项目免费。
  * [BugBug](https://bugbug.io/) - 轻量级 Web 应用测试自动化工具。易学、无需编码。可在自己的电脑上免费运行不限测试。云监控和 CI/CD 集成需额外月费。
  * [checkbot.io](https://www.checkbot.io/) - 浏览器扩展，检测你的网站是否遵循 50 多项 SEO、速度和安全最佳实践。小型网站免费。
  * [Checkly](https://checklyhq.com) - 面向现代 DevOps 的代码优先合成监控。以传统厂商几分之一的价格监控你的 API 和应用。基于监控即代码工作流和 Playwright。面向开发者的慷慨免费层。
  * [CORS-Tester](https://cors-error.dev/cors-tester/) - 面向开发者和 API 测试者的免费工具，检查 API 是否对指定域名启用 CORS 并找出缺口。给出可落地的洞察。
  * [cypress.io](https://www.cypress.io/) - 对任何在浏览器中运行的东西进行快速、简单、可靠的测试。Cypress Test Runner 永久免费开源，无任何限制。Cypress Dashboard 对开源项目免费，最多 5 个用户。
  * [defectly.ai](https://defectly.ai) - AI 浏览器测试器，适用于你拥有的 staging 或任何低级别环境及 Pull Request 预览部署，在提交上给出通过/失败检查，每个 Bug 生成一个 GitHub issue。公共仓库扫描免费；私有仓库从免费欢迎积分开始。
  * [Emuly](https://emuly.xyz) - 在云端免费运行 Android 模拟器。使用你的 GitHub Codespaces 免费额度。
  * [everystep-automation.com](https://www.everystep-automation.com/) - 录制并重放在浏览器中的所有操作并生成脚本，免费（选项较少）
  * [gridlastic.com](https://www.gridlastic.com/) - Selenium Grid 测试，免费计划最多 4 个并发 Selenium 节点/10 次 Grid 启动/每月 4,000 测试分钟
  * [katalon.com](https://katalon.com) - 提供测试平台，帮助不同测试成熟度的各种规模团队，包括 Katalon Studio、TestOps（+视觉测试免费）、TestCloud 和 Katalon Recorder。
  * [Keploy](https://keploy.io/) - Keploy 是面向开发者的功能测试工具包。录制 API 调用即可生成 API 的 E2E 测试（KTests）和 mock/桩（KMocks）。开源项目免费。
  * [Lastest](https://lastest.cloud) - 快速交付，别搞坏东西。AI 辅助的视觉验证和真正可信赖的测试。永久免费计划：1 个项目、每月 500 运行器分钟、1 个并发运行，无需信用卡。
  * [loadmill.com](https://www.loadmill.com/) - 通过分析网络流量自动创建 API 和负载测试。每月免费模拟最多 50 个并发用户、最长 60 分钟。
  * [lost-pixel.com](https://lost-pixel.com) - 为你的 Storybook、Ladle、Histoire 故事和 Web 应用提供整体视觉回归测试。团队成员不限，开源完全免费，每月 7,000 张快照。
  * [OpenWebhook](https://openwebhook.co) - 临时 webhook URL 和实时检查器。无需注册。事件历史保存在浏览器中。自定义 slug 和远程转发为付费功能。
  * [pagegym.com](https://pagegym.com) - 负载行为与页面速度分析及优化工具。免费计划每天 10 次测试、每周 5 个实验、每月最多 15GB 摄入数据。
  * [percy.io](https://percy.io) - 为任意 Web 应用、静态站点、样式指南或组件库添加视觉测试。团队成员不限、演示应用、项目不限，每月 5,000 张快照。
  * [qase.io](https://qase.io) - 面向开发和 QA 团队的测试管理系统。管理测试用例、组织测试运行、执行测试、跟踪缺陷并衡量影响。免费层含全部核心功能，附件可用 500MB，最多 3 个用户。
  * [Repeato](https://repeato.app/) - 基于计算机视觉和 AI 构建的无代码移动应用测试自动化工具。
    适用于原生应用、Flutter、react-native、Web、ionic 等众多应用框架。免费计划限 iOS 10 个测试、Android 10 个测试，但包含付费计划的大部分功能，含不限测试运行。
  * [Requestly](https://requestly.com/) - 拦截、重定向和模拟 HTTP 请求的开源 Chrome 扩展。
    提供[调试器](https://requestly.com/products/web-debugger/)、[Mock 服务器](https://requestly.com/products/mock-server/)、[API 客户端](https://requestly.com/products/api-client/)和[会话录制](https://requestly.com/products/session-book/)。重定向 URL、修改 HTTP 头、模拟 API、注入自定义 JS、修改 GraphQL 请求、生成 Mock API 端点、录制含网络和控制台日志的会话。免费层最多创建 10 条规则。开源免费。
  * [Sample Files](https://mzeeshan.me/tools/sample-files) - 免费测试文件合集，涵盖视频、音频、文档和压缩包格式，适用于测试和 QA。
  * [seotest.me](https://seotest.me/) - 免费站内 SEO 网站测试器。每天 10 次免费网站爬取。实用的 SEO 学习资源，以及针对任何技术栈网站改进站内 SEO 效果的建议。
  * [Sherlo](https://sherlo.io) - React Native 应用的视觉回归测试。免费计划：每月 1,000 张快照，iOS 和 Android 模拟器。
  * [snippets.uilicious.com](https://snippets.uilicious.com) - 类似 CodePen，但用于跨浏览器测试。UI-licious 让你像写用户故事一样写测试，并提供免费平台 UI-licious Snippets，无需注册即可在 Chrome 上运行不限测试，单次运行最长 3 分钟。发现 Bug？复制测试的唯一 URL，向开发者精确展示如何复现。
  * [SSR（服务端渲染）检查器](https://www.crawlably.com/ssr-checker/) - 通过可视化对比页面的服务端渲染版本与常规版本，检查任意 URL 的 SSR（服务端渲染）。
  * [stateofpixel](https://stateofpixel.com) - 在合并前捕获 UI 回退。你的 CI 用 Playwright、Storybook 或任何能写 PNG 的工具截图，由人在 Pull Request 上审批每个变更。开源可自托管。10GB 以内免费。
  * [testingbot.com](https://testingbot.com/) - Selenium 浏览器和设备测试，[开源免费](https://testingbot.com/open-source)
  * [Testspace.com](https://testspace.com/) - 发布自动化测试结果的仪表盘，以及基于 GitHub 将手动测试实现为代码的框架。服务[对开源免费](https://github.com/marketplace/testspace-com)，每月 450 条结果。
  * [tesults.com](https://www.tesults.com) - 测试结果报告、发布记录和测试用例管理，带供 AI 智能体使用的 MCP 服务器。免费计划不限用户、5 个目标、每次运行最多 100 个测试用例、30 天结果历史。开源项目免费 Standard 计划。
  * [UI Verify](https://uiverify.ai) - 面向 Storybook、Playwright 和 Vitest 的视觉回归测试，为编码智能体而建。每月 10,000 张快照免费，无需信用卡。开源项目每月 50,000 张。
  * [UseWebhook.com](https://usewebhook.com) - 在浏览器中捕获和检查 webhook。转发到 localhost，或从历史重放。免费使用。
  * [Vaadin](https://vaadin.com) - 用 Java 或 TypeScript 构建可扩展 UI，利用集成工具、组件和设计系统更快迭代、更好设计、简化开发流程。项目不限，五年免费维护。
  * [VibeView](https://vibeview.io) - 基于浏览器的 iOS、Android、Apple TV 和 Android TV 模拟器，支持从录制流程或自然语言指令生成 AI 测试自动化。免费层含 2 个并发会话、每月 30 分钟流式时长。自带 API key 可绕过内置 AI 用量额度。
  * [VisualCI](https://visualci.com) - 面向 PDF、截图、JSON、HTML 和文本的视觉回归与快照测试；你的编码智能体通过 MCP 审查每个变更。免费计划：每月 25,000 积分（每检查一张快照 1 分，每次图片 diff 10 分）。公开开源项目每月 1,000,000 积分免费。
  * [webhook.site](https://webhook.site) - 用自定义 URL 验证 webhook、出站 HTTP 请求或邮件。临时 URL 和邮箱地址永远免费。
  * [websitepulse.com](https://www.websitepulse.com/tools/) - 各种免费网络和服务器工具。
  * [kogiQA](https://kogiqa.com) - 无需选择器即可工作的 Web UI 自动化工具。每位开发者每月免费 500 次操作。

**[⬆️ 返回目录](#目录)**

## 安全与PKI

  * [aikido.dev](https://www.aikido.dev) - 一体化应用安全平台，覆盖 SCA、SAST、CSPM、DAST、密钥、IaC、恶意软件、容器扫描、EOL 等。免费计划含 2 个用户，扫描 10 个仓库、1 个云、2 个容器和 1 个域名。
  * [CertAvert](https://certavert.com/monitoring) - 监控任意端口的 SSL/TLS 证书，检查到期、证书链问题、吊销、主机不匹配。25 个域名全功能免费监控，通过邮件、Slack、Teams 或 Discord 获取到期通知。注册无需信用卡。
  * [CertKit](https://www.certkit.io/certificate-management) - 管理 SSL 证书签发、续期和监控。搜索证书透明度日志。Beta 期后 3 张证书、1 个用户免费。
  * [CertObserver CT Search](https://certobserver.com/ct-search) - 查找记录在证书透明度日志中的公开 SSL/TLS 证书。CT 搜索免费，CT 监控不免费。
  * [CertPost](https://www.certpost.ai) - 443 端口或自定义端口（SMTP/IMAP）的实时 SSL/TLS 证书监控。读取线路上实际提供的证书，完整证书链验证，到期前通过邮件或 webhook 告警。免费层永久监控 3 张证书。
  * [Chainguard](https://www.chainguard.dev/) - 加固的极简容器镜像和软件供应链安全平台。Starter 计划免费无需信用卡：5 个用户、5 个容器镜像、每月 50,000 次依赖拉取和 100GB 制品存储。
  * [Corgea](https://corgea.com/) - 免费的自主安全平台，跨 20 多种语言和框架发现、验证并修复不安全代码和包。免费计划含 1 个用户、2 个仓库。
  * [crypteron.com](https://www.crypteron.com/) - 云优先、开发者友好的安全平台，防止 .NET 和 Java 应用的数据泄露
  * [ctlogs.dev](https://ctlogs.dev/) - 按域名、子域名、组织、IP 地址、序列号或指纹搜索公开的证书透明度 TLS 证书记录，可通过网站或 JSON API。非商业用途免费 API key：每月 10,000 积分、每小时 100 次请求。一次一个请求，覆盖当前有效或近 90 天内过期的证书。
  * [CyberChef](https://gchq.github.io/CyberChef/) - 简单直观的 Web 应用，无需复杂工具或编程语言即可分析和解码/编码数据。堪称密码学与加密的瑞士军刀。所有功能免费无限制。想自托管可取开源版本。
  * [CyberShield Studio](https://cybershieldstudio.com/) - 面向电商店主和开发者的安全监控。每周扫描 JavaScript 变更或注入、同意前跟踪、安全头配置，以及有漏洞的客户端库和 WordPress 插件。免费计划监控 1 个商店（首页+结账路径），30 天历史。无需信用卡。
  * [DJ Checkup](https://djcheckup.com) - 用这款免费自动化体检工具扫描你的 Django 站点安全缺陷。Fork 自 Pony Checkup 站点。
  * [Doppler](https://doppler.com/) - 通用密钥管理器，管理应用密钥和配置，支持同步到各云服务商。5 个用户免费，含基础访问控制。
  * [Dotenv](https://dotenv.org/) - 快速安全地同步你的 .env 文件。别再通过 Slack、邮件等不安全渠道分享 .env 文件，也再不会丢失重要的 .env 文件。最多 3 名队友免费。
  * [GitGuardian](https://www.gitguardian.com) - 通过自动化密钥检测和修复，让密钥远离源代码。扫描 Git 仓库中 350 多种密钥和敏感文件——个人和 25 名开发者以内的团队免费。
  * [HasMySecretLeaked](https://gitguardian.com/hasmysecretleaked) - 免费搜索公共 GitHub 仓库、gist、issue 和评论中暴露的 2000 万个密钥
  * [Have I been pwned?](https://haveibeenpwned.com) - 获取数据泄露信息的 REST API。
  * [HimitsuShell](https://himitsushell.com) - Shell 脚本 DRM 编译器，用内嵌 shell 解释器和反调试将 shell 脚本转为混淆二进制（shc 的替代品）。Web 版免费不限。
  * [hostedscan.com](https://hostedscan.com) - 面向 Web 应用、服务器和网络的在线漏洞扫描器。每月 10 次免费扫描。
  * [Infisical](https://infisical.com/) - 开源平台，让你在团队和基础设施中管理开发者密钥：从本地开发到 staging/生产第三方服务全覆盖。最多 5 名开发者免费。
  * [inspect.software](https://inspect.software/) - 自动化开源仓库审计的公开记录：安全态势、可维护性、依赖健康度和恶意包检查，带版本化方法论和评级徽章。免费层：完整访问所有已发布报告，自动覆盖达到公共利益阈值的仓库（≥500 star、≥50 fork，或组织所有且 ≥250 star），可嵌入徽章，低于阈值仓库的 100 初始积分（5 次检查）。
  * [Internet.nl](https://internet.nl) - 测试 IPv6、DNSSEC、HTTPS、DMARC、STARTTLS 和 DANE 等现代互联网标准
  * [IntoDNS.ai](https://intodns.ai) - DNS 和邮件安全分析器，检查 SPF、DKIM、DMARC、DNSSEC、BIMI、MTA-STS 和 40 多个黑名单，带 AI 解释和修复建议。100% 免费，无需注册。
  * [letsencrypt.org](https://letsencrypt.org/) - 免费 SSL 证书颁发机构，证书受所有主流浏览器信任
  * [meterian.io](https://www.meterian.io/) - 监控 Java、JavaScript、.NET、Scala、Ruby 和 NodeJS 项目依赖中的安全漏洞。1 个私有项目免费，开源项目不限。
  * [Mozilla Observatory](https://observatory.mozilla.org/) - 发现并修复你站点的安全漏洞。
  * [Otterwatch](https://otterwatch.dev/) - 每日 SSL/TLS 证书监控：到期告警（30/7/1 天）、证书链和 OCSP 吊销检查、证书透明度签发历史。5 个域名永久免费，无需信用卡。
  * [pkgscan.dev](https://pkgscan.dev) - 多引擎供应链扫描器，支持 npm、PyPI、VS Code 扩展、Cargo、Maven、NuGet、RubyGems、Go 和 AI 智能体技能。检查恶意软件和已知漏洞，含无需上传的哈希查询。免费层：每月 5 次扫描，含完整发现。
  * [Protectumus](https://protectumus.com) - 免费网站安全检查、站点杀毒和面向 PHP 的服务器防火墙（WAF）。免费层注册用户可收邮件通知。
  * [Public Cloud Threat Intelligence](https://cloudintel.himanshuanand.com/) - 针对公有云基础设施的高置信度失陷指标（IOC），部分在 GitHub 上提供（https://github.com/unknownhad/AWSAttacks）。完整清单通过 API 提供
  * [Safety](https://www.getsafety.com/) - 面向 Python、JavaScript 和 Docker 依赖的软件供应链安全。免费计划覆盖单用户 1 个代码库、每月 100 次扫描，仅限非商业用途。
  * [qualys.com](https://www.qualys.com/community-edition) - 发现 Web 应用漏洞，审计 OWASP 风险
  * [SikkerKey](https://sikkerkey.com) - 机器认证的密钥管理器，免费含 2 个项目、2 台引导机器、20 个密钥和 7 天审计日志保留。
  * [Smart Grow Vault](https://vault.smart-grow.app/) - 管理环境变量和密钥的安全企业级平台。免费层最多 3 个应用、每项目 150 个密钥。
  * [Socket](https://socket.dev) - 面向个人开发者、小团队和开源项目的免费供应链安全。含免费应用和防火墙 CLI 工具，保护代码免受有漏洞和恶意依赖侵害。检测 70 多种供应链风险指标。
  * [ssllabs.com](https://www.ssllabs.com/ssltest/) - 深入分析任意 SSL Web 服务器的配置
  * [SubdomainWatch](https://www.subdomainwatch.com/) - 攻击面监控和 CI/CD 接管防护。免费独立 DNS 扫描器、带 SARIF 导出的 GitHub Action，以及持续资产监控层。
  * [Sucuri SiteCheck](https://sitecheck.sucuri.net) - 免费网站安全检查和恶意软件扫描
  * [TestTLS.com](https://testtls.com) - 测试 SSL/TLS 服务的安全服务器配置、证书、证书链等。不限于 HTTPS。
  * [Topscan.me](https://topscan.me/free-plan) - SaaS 漏洞扫描平台。免费：每周对 1 台主机做完整基础设施扫描，周边一切的发现与攻击面分析，1 个仓库、1 个用户，带修复建议的发现和安全评分。
  * [tridentstack.com](https://tridentstack.com) - Windows、macOS 和 Linux 终端的补丁、漏洞和合规管理。最多 200 个终端永久免费，全功能包含，无需信用卡。
  * [Virgil Security](https://virgilsecurity.com/) - 在你的数字方案中实现端到端加密、数据库保护、IoT 安全等的工具和服务。最多 250 个用户的应用免费。
  * [semgrep](https://semgrep.dev) - 用 SAST 和 SCA 扫描代码安全问题和有漏洞的依赖。免费层最多 10 名贡献者、10 个私有仓库（公共仓库不限）。
  * [SnapEnv](https://snapenv.io/) - 面向开发团队的安全环境变量管理器。静态 AES-256-GCM 加密、CLI、Kubernetes operator 和审计日志。免费计划永久含 3 个项目、3 名成员、每项目 3 个环境。

**[⬆️ 返回目录](#目录)**

## 认证授权与用户管理

  * [360username](https://360username.com/) - 免费工具，在 90 多个社交平台上搜索用户名，找到匹配的个人主页。
  * [Aserto](https://www.aserto.com) - 面向应用和 API 的细粒度授权即服务。1000 MAU 和 100 个授权器实例以内免费。
  * [asgardeo.io](https://wso2.com/asgardeo) - 无缝集成 SSO、MFA、无密码认证等。含前端和后端应用 SDK。1000 MAU 和 5 个身份提供方以内免费。
  * [Auth0](https://auth0.com/) - 托管 SSO。免费计划含 25,000 MAU、不限社交连接、自定义域名等。
  * [Authgear](https://www.authgear.com) - 几分钟内为你的应用接入无密码、OTP、2FA、SSO。前端全部包含。5000 MAU 以内免费。
  * [Authress](https://authress.io/) - 认证登录和访问控制，任意项目不限身份提供方。Facebook、Google、Twitter 等。前 1000 次 API 调用免费。
  * [Authy](https://authy.com) - 多设备双因素认证（2FA），带备份。Google Authenticator 的即插即用替代品。100 次成功认证以内免费。
  * [Cerbos Hub](https://www.cerbos.dev/product-cerbos-hub) - 完整的授权管理系统，用于编写、测试和部署访问策略。细粒度授权和访问控制，每月 100 个活跃主体以内免费。
  * [Clerk](https://clerk.com) - 用户管理、认证、2FA/MFA，预置登录、注册、用户资料等 UI 组件。免费计划含不限应用、每应用 50,000 MRU 上限、3 个仪表盘席位等。
  * [Cloud-IAM](https://www.cloud-iam.com/) - Keycloak 身份与访问管理即服务。100 个用户、1 个 realm 以内免费。
  * [Descope](https://www.descope.com/) - 高度可定制的认证流程，同时提供无代码和 API/SDK 两种方式，每月 7,500 活跃用户、50 个租户（最多 5 个 SAML/SSO 租户）免费。
  * [duo.com](https://duo.com/) - 网站或应用的双因素认证（2FA）。10 个用户免费，全部认证方式、不限集成、硬件令牌。
  * [Frontegg](https://frontegg.com) - 面向 B2B SaaS 的客户身份：认证、SSO/SCIM、MFA、RBAC 和多租户用户管理。免费计划含 7,500 MAU
  * [Kinde](https://kinde.com/) - 简单健壮的认证，几分钟即可集成到你的产品。起步所需的一切，7,500 免费 MAU。
  * [logintc.com](https://www.logintc.com/) - 通过推送通知的双因素认证（2FA），10 个用户免费，支持 VPN、网站和 SSH
  * [Logto](https://logto.io/) - 开发、保护和管理你产品的用户身份——认证和授权兼顾。5,000 MAU 以内免费，提供开源自托管选项。
  * [MojoAuth](https://mojoauth.com/) - MojoAuth 让你在几分钟内为 Web、移动或任意应用实现无密码认证。
  * [Okta](https://developer.okta.com/signup/) - 用户管理、认证和授权。每月 100 个活跃用户以内免费。
  * [Ory](https://ory.sh/) - AuthN/AuthZ/OAuth2.0/零信任托管安全平台。开发者账号永久免费，含全部安全功能、不限团队成员、200 日活跃用户、每月 2.5 万次权限检查。
  * [Permit.io](https://permit.io) - 授权即服务平台，为可扩展微服务提供 RBAC、ABAC 和 ReBAC，实时更新，无代码策略 UI。每月 1000 活跃用户免费层。
  * [Phase Two](https://phasetwo.io) - Keycloak 开源身份与访问管理。免费 realm 最多 1000 用户、最多 10 个 SSO 连接，基于 Phase Two 的 Keycloak 增强容器，含[组织](https://phasetwo.io/product/organizations/)扩展。
  * [PropelAuth](https://propelauth.com) - 几行代码即可立即向任意规模的企业销售，200 个用户和 1 万封事务邮件以内免费（带水印品牌："Powered by PropelAuth"）。
  * [Scalekit](https://scalekit.com) - 面向 B2B SaaS 的企业 SSO（SAML、OIDC）、SCIM 配置和社交登录。免费层含 100 万 MAU、100 个组织、1 个 SSO 连接、1 个 SCIM 连接。
  * [Hexclave](https://stack-auth.com) - 不糟糕的开源认证。最开发者友好的方案，5 分钟即可上手。自托管免费，或选择托管 SaaS 版，1 万免费月活跃用户。
  * [Stytch](https://www.stytch.com/) - 一体化平台，提供认证和反欺诈的 API 与 SDK。免费计划含 10,000 月活跃用户、不限组织、5 个 SSO 或 SCIM 连接、1,000 个 M2M token。
  * [SuperTokens](https://supertokens.com/) - 原生集成到你应用的开源用户认证——快速上手的同时掌控用户和开发者体验。5000 MAU 以内免费。
  * [Unkey](https://www.unkey.com/) - 开源 API key 管理和速率限制平台。每月 100,000 次请求和 100 个活跃 API key 以内免费，完整使用 key 创建、吊销和速率限制能力。
  * [WorkOS](https://workos.com/) - 免费用户管理和认证，最多 100 万 MAU。支持邮箱+密码、社交认证、Magic Auth、MFA 等。
  * [ZITADEL Cloud](https://zitadel.com) - 开箱即用的用户和访问管理，支持多租户（B2B）场景。25,000 次认证请求以内免费，含全部安全功能（OTP、无密码、策略等不设付费墙）。


**[⬆️ 返回目录](#目录)**

## 移动应用分发与反馈

  * [Appho.st](https://appho.st) - 移动应用托管平台。免费计划含 5 个应用、每月 50 次下载、单文件最大 100MB。
  * [BetaLobby](https://betalobby.com) - 面向 Android 开发者的封闭测试平台，在 16 人开发团队内分发 Google Play 预发布构建，验证安装并跟踪 14 天每日签到，满足 12 名测试者的生产要求。免费，无付费计划。
  * [Diawi](https://www.diawi.com) - 将 iOS 和 Android 应用直接部署到设备。免费计划：应用上传、密码保护链接、1 天有效期、10 次安装。
  * [GetUpdraft](https://www.getupdraft.com) - 分发移动应用供测试。免费计划含 1 个应用项目、3 个应用版本、500MB 存储、每月 100 次应用安装。
  * [InstallOnAir](https://www.installonair.com) - 通过 OTA 分发 iOS 和 Android 应用。免费计划：不限上传、私有链接，访客 2 天有效期，注册用户 60 天。
  * [Loadly](https://loadly.io) - iOS 和 Android 测试应用分发服务，完全免费，不限下载、高速下载、不限上传。
  * [DistApp](https://distapp.app) - 管理和分发 Android、iOS 和桌面应用。适用于测试分发或自行分发。免费试用：2 个应用、1 个组织、100MB 存储、不限下载，也可自托管。
  * [WishKit](https://www.wishkit.io) - 面向 iOS 和 Web 应用的应用内功能请求与反馈看板，用户提交并投票功能。永久免费计划无需绑卡：1 个项目、iOS 和 Web SDK、不限用户，展示前 5 条功能请求。

**[⬆️ 返回目录](#目录)**

## 管理系统

  * [bitnami.com](https://bitnami.com/) - 在 IaaS 上部署预置应用。免费管理 1 台 AWS micro 实例
  * [Esper](https://esper.io) - 面向 Android 设备的 MDM 和 MAM，带 DevOps。100 台设备免费，含 1 个用户许可和 25MB 应用存储。
  * [jamf.com](https://www.jamf.com/) - iPad、iPhone 和 Mac 的设备管理，3 台设备免费
  * [Miradore](https://miradore.com) - 设备管理服务。随时掌握设备群状态，免费保护不限数量设备。免费计划提供基础功能。
  * [ploi.io](https://ploi.io/) - 服务器管理工具，轻松管理和部署服务器与站点。1 台服务器免费。
  * [runcloud.io](https://runcloud.io/) - 主要面向 PHP 项目的服务器管理。最多 1 台服务器免费。
  * [serveravatar.com](https://serveravatar.com) - 通过自动化配置管理和监控基于 PHP 的 Web 服务器。1 台服务器免费。
  * [xcloud.host](https://xcloud.host) - 界面友好的服务器管理和部署平台。1 台服务器免费。

**[⬆️ 返回目录](#目录)**

## 消息与流处理

  * [Ably](https://www.ably.com/) - 实时消息服务，带在线状态、持久化和保证投递。免费计划含每月 300 万条消息、100 峰值连接、100 峰值频道。
  * [cloudamqp.com](https://www.cloudamqp.com/) - RabbitMQ 即服务。Little Lemur 计划：每月最多 100 万条消息、最多 20 并发连接、最多 100 队列、最多 10,000 条排队消息，多节点分布在不同可用区
  * [courier.com](https://www.courier.com/) - 单一 API 覆盖推送、应用内、邮件、聊天、短信等消息渠道，带模板管理等功能。免费计划含每月 10,000 条消息。
  * [EMQX Serverless](https://www.emqx.com/en/cloud/serverless-mqtt) - 几秒即可获得的弹性安全无服务器 MQTT broker。每月 100 万会话分钟永久免费（无需信用卡）。
  * [Engage](https://engage.so/) - 面向 SaaS 的一体化客户互动与自动化工具（邮件、推送、短信、产品导览、横幅等）。每月 1,000 活跃用户以内免费。
  * [GravEx Chat](https://chat.gravex.app/en/) - 免费聊天 SDK，适用于 Web、Android、iOS 等任意客户端。创建 API key，连同 [llms.txt](https://chat.gravex.app/en/llms.txt) 交给你的智能体（Claude、Codex……），你的服务就拥有了 messenger。就这么简单。
  * [HiveMQ](https://www.hivemq.com/mqtt-cloud-broker/) - 将你的 MQTT 设备连接到云原生 IoT 消息 broker。最多 100 台设备永久免费连接（无需信用卡）。
  * [httpSMS](https://httpsms.com) - 把你的 Android 手机当作 SMS 网关收发短信。每月免费收发最多 200 条消息。
  * [knock.app](https://knock.app) - 面向开发者的通知基础设施。一次 API 调用即可发送到应用内、邮件、短信、Slack、推送等多个渠道。免费计划含每月 10,000 条消息。
  * [notifysphere.net](https://notifysphere.net/) - 面向 SaaS 的一体化客户互动与自动化工具（推送通知、WhatsApp 消息、帮助台、跟踪链接和事件跟踪）。每月 1,000 活跃用户以内免费。
  * [Novu.co](https://novu.co) - 面向开发者的开源通知基础设施。简单组件和 API，在一处管理所有通信渠道：邮件、短信、私信、应用内和推送。免费计划含每月 30,000 条通知，90 天保留。
  * [ntail.io](https://ntail.io/) - 无服务器 Apache Kafka 流服务。免费计划含入站 200 KiB/s、出站 400 KiB/s、1 天保留、最多 10 个 topic。无需绑卡，无时限。
  * [Pingram.io](https://www.pingram.io/) - 5 分钟搭建通信基础设施。免费层含：100 条短信和通话、3000 封邮件、推送、Slack、MS Teams、WhatsApp 等。
  * [Pocket Alert](https://pocketalert.app) - 向你的 iOS 和 Android 设备发送推送通知。通过 API 或 Webhook 轻松集成，完全掌控告警。免费计划：每天 50 条消息，1 台设备、1 个应用。
  * [pubnub.com](https://www.pubnub.com/) - Swift、Kotlin 和 React 消息，每月 100 万次事务。一次事务可含多条消息。
  * [pusher.com](https://pusher.com/) - 实时消息服务。最多 100 个并发连接、每天 200,000 条消息免费
  * [scaledrone.com](https://www.scaledrone.com/) - 实时消息服务。最多 20 个并发连接、每天 100,000 个事件免费
  * [SMSGate](https://sms-gate.app) - Android™ 的 SMS 网关，通过云路由用你的设备收发短信。完全免费的云服务（每天超过 10,000 条消息建议提前告知，以保障所有用户的服务质量）。
  * [SuprSend](https://www.suprsend.com/) - SuprSend 是通知基础设施，以 API 优先的方式简化产品通知。一个通知 API 即可在多渠道创建和投递事务、定时和互动通知。免费计划每月 10,000 条通知，含摘要、批量、多渠道、偏好、租户、广播等不同工作流节点。
  * [synadia.com](https://synadia.com/ngs) - [NATS.io](https://nats.io) 即服务。全球覆盖，AWS、GCP 和 Azure。永久免费：4k 消息大小、50 活跃连接、每月 5GB 数据。
  * [textbee.dev](https://textbee.dev) - 开源 Android SMS 网关。通过 REST API 和 webhook 用你自己的 Android 设备收发短信。每月免费收发最多 300 条消息。
  * [webpushr](https://www.webpushr.com/) - Web 推送通知——最多 1 万订阅者免费，不限推送通知，浏览器内消息
  * [vask](https://vask.dev) - 实时消息服务，兼容 Pusher。开发者层仅限本地开发，免费含 100 并发连接、每月 1,000,000 次广播、不限客户端事件、32kb 消息大小。

**[⬆️ 返回目录](#目录)**

## 日志管理

  * [bugfender.com](https://bugfender.com/) - 每天最多 10 万行日志免费，保留 24 小时
  * [log.dog](https://log.dog/) - LogDog 是带 Web UI 的远程调试/日志 SDK（iOS 和 Android）。实时捕获所有日志、请求和事件并允许拦截。每月最多 100MB 日志免费
  * [logflare.app](https://logflare.app/) - 每应用每月最多 12,960,000 条免费，保留 3 天
  * [Better Stack Logs](https://betterstack.com/log-management) - 基于 ClickHouse、兼容 SQL 的日志管理。免费计划含 3GB 日志，保留 3 天。
  * [logzab.com](https://logzab.com/) - 审计跟踪管理系统。每月 1,000 条用户活动日志免费，保留 1 个月，最多 5 个项目。
  * [ManageEngine Log360 Cloud](https://www.manageengine.com/cloud-siem/) - ManageEngine 提供的日志管理服务。免费计划提供 50GB 存储，存储保留 15 天，搜索保留 7 天。
  * [openobserve.ai](https://openobserve.ai/) - 每月 200GB 摄入免费，保留 15 天
  * [Smart Grow Logs](https://logs.smart-grow.app/) - 集中式日志管理平台，端到端加密、实时告警、多平台 SDK。免费层每天最多 3,000 条日志。

**[⬆️ 返回目录](#目录)**

## 翻译管理

  * [AutoLocalise.com](https://www.autolocalise.com/) - 无需管理翻译文件即可即时本地化。每月最多 10,000 字符免费，语言不限。
  * [crowdin.com](https://crowdin.com/) - 开源项目不限项目、不限字符串和协作者
  * [Free PO editor](https://pofile.net/free-po-editor) - 对所有人免费
  * [Lingo.dev](https://lingo.dev) - 开源 AI 驱动的 Web 和移动本地化 CLI。自带 LLM，或通过 Lingo.dev 托管本地化引擎每月免费 10,000 词。
  * [lingohub.com](https://lingohub.com/) - 最多 3 个用户免费，开源永久免费
  * [Localhero.ai](https://localhero.ai) - 每个 Pull Request 自动生成符合品牌调性的翻译，带术语表和翻译记忆。1 个项目免费，每月 250 翻译积分（约 4,000 词）。
  * [localazy.com](https://localazy.com) - 1000 条源语言字符串免费，语言不限、贡献者不限，初创和开源优惠
  * [Localit](https://localit.io) - 快速、开发者友好的本地化平台，无缝免费的 GitHub/GitLab 集成，AI 辅助和人工翻译，慷慨的免费计划（含 2 个用户、500 个 key、不限项目）。
  * [localizely.com](https://localizely.com/) - 开源免费
  * [Loco](https://localise.biz/) - 最多 2000 条翻译免费，翻译者不限，每项目 10 种语言、1000 个可翻译资源
  * [POEditor](https://poeditor.com/) - 最多 1000 条字符串免费
  * [SimpleLocalize](https://simplelocalize.io/) - 最多 100 个翻译 key 免费，字符串不限、语言不限，初创优惠
  * [Texterify](https://texterify.com/) - 单用户免费
  * [Tolgee](https://tolgee.io) - 免费 SaaS（翻译量有限），自托管版本永久免费
  * [transifex.com](https://www.transifex.com/) - 开源免费

**[⬆️ 返回目录](#目录)**

## 监控

  * [12happy](https://www.12hpy.com/) - 免费的正常运行时间监控服务，为你的产品提供状态页。iOS 和 Android 应用，通过 Slack、Telegram 和邮件通知。多个监控地点。免费计划含 50 个监控项，每 5 分钟检查一次。
  * [Uptimeify](https://uptimeify.io/status-pages) - 永久免费状态页，含自定义域名、订阅者（邮件、Slack、Teams、webhook 和 RSS）以及带事后复盘的维护公告。完全托管在欧盟境内。
  * [Pingzen](https://pingzen.dev) - 免费的正常运行时间和 API 监控，最多 55 个监控项、1 分钟检查间隔、即时告警。
  * [Pingzo](https://www.pingzoapp.com) - 免费层提供 1 个正常运行时间/API 监控项，15 分钟检查间隔，即时邮件告警。
  * [Accesserty Pulse](https://accesserty.com/en/pulse) - Accesserty Pulse 监控线上网站的交互信号和可检测的无障碍风险。对所有人提供免费计划，另有 14 天 Pro 试用。
  * [AlertKick](https://www.alertkick.com) - 一个产品集成服务器安全（Linux eBPF 代理）、正常运行时间监控、值班告警/状态页。免费层含 10 个正常运行时间监控和心跳、5 分钟检查间隔、7 天保留。
  * [assertible.com](https://assertible.com) - 自动化 API 测试和监控。面向团队和个人的免费计划。
  * [Better Stack](https://betterstack.com/better-uptime) - 一个产品集成正常运行时间监控、事件管理、值班排班/告警和状态页。免费计划含 10 个监控项，3 分钟检查频率，含状态页。
  * [bleemeo.com](https://bleemeo.com) - 3 台服务器、5 个正常运行时间监控免费，用户不限、仪表盘不限、告警规则不限。
  * [checklyhq.com](https://checklyhq.com) - 面向开发者的开源 E2E/合成监控和深度 API 监控。免费计划含 1 个用户、1 万次 API 和网络检查/1500 次浏览器检查运行。
  * [Checkmeup](https://checkmeup.net) - Cron、正常运行时间、SSL、域名、端口和 DNS 监控，带状态页。10 个监控项免费，5 分钟检查，无需绑卡。
  * [Core Web Vitals History](https://punits.dev/core-web-vitals-historical/) - 查询某个 URL 或网站的 Core Web Vitals 历史。
  * [cronalive.com](https://cronalive.com) - cron 作业的心跳监控，另有 HTTP 正常运行时间和 TLS 到期检查，以及从调度器自动创建检查的 Laravel 包。免费层含 10 个检查、HTTP 间隔最短 5 分钟、30 天历史、每月 5 万次 ping。
  * [cronitor.io](https://cronitor.io/) - cron 作业、网站、API 等的性能洞察和正常运行时间监控。免费层含 5 个监控项。
  * [watchcron.com](https://watchcron.com) - 带心跳 ping 和告警的 cron 作业监控。免费层最多 5 个监控项，邮件通知。
  * [datadoghq.com](https://www.datadoghq.com/) - 最多 5 个节点免费
  * [DeadBro](https://www.deadbro.com) - 按请求计费的 Rails APM：实时 trace、慢 SQL、N+1 检测和错误跟踪。每月 5 万请求永久免费，7 天保留、1 个应用、1 个正常运行时间检查、邮件告警。无需信用卡。
  * [deadmanssnitch.com](https://deadmanssnitch.com/) - cron 作业监控。1 个免费 snitch（监控项），推荐他人注册可获更多
  * [downtimemonkey.com](https://downtimemonkey.com/) - 60 个正常运行时间监控项，5 分钟间隔。邮件、Slack 告警。
  * [drumbeats.io](https://drumbeats.io/) - Cron、心跳和正常运行时间监控，带事件管理和状态页。最多 50 个监控项免费，1 分钟间隔，团队席位不限。
  * [economize.cloud](https://economize.cloud) - Economize 通过组织云资源来优化和报告成本，帮你揭开云基础设施成本的面纱。每月 Google Cloud Platform 消费 5,000 美元以内免费。
  * [fivenines.io](https://fivenines.io/) - Linux 服务器监控，实时仪表盘和告警——最多 5 台受监控服务器永久免费，60 秒间隔。无需信用卡。
  * [FlareWarden](https://flarewarden.com) - 正常运行时间、内容、依赖和 SSL 监控，多区域验证和状态页。免费计划含 15 个监控项、5 分钟检查、90 天历史。
  * [Gairė](https://gaire.lt/en) - 用于研究、价格变动、缺货/到货监控的网页变更监控。免费计划最多 10 个页面每小时检查，通过短信、邮件、Webhook、Slack/Discord/Telegram 集成告警。无需绑卡。
  * [Grafana Cloud](https://grafana.com/products/cloud/) - Grafana Cloud 是可组合的可观测性平台，将指标和日志与 Grafana 集成。免费：3 个用户、10 个仪表盘、100 条告警，Prometheus 和 Graphite 指标存储（10,000 序列、14 天保留），Loki 日志存储（50GB 日志、14 天保留）
  * [healthchecks.io](https://healthchecks.io) - 监控你的 cron 作业和后台任务。最多 20 个检查免费。
  * [hypermonitors.com](https://hypermonitors.com) - 从三个不同地点（苏黎世-纽约-新加坡）监控你的基础设施，每次故障在告警发出前都会由第二地点复核。5 个监控项、5 分钟检查永久免费。
  * [incidenthub.cloud](https://incidenthub.cloud/) - 云和 SaaS 状态页聚合器——20 个监控项和 2 个通知渠道（Slack 和 Discord）永久免费。
  * [inspector.dev](https://www.inspector.dev) - 不到一分钟搭建完整的实时监控仪表盘，含永久免费层。
  * [instatus.com](https://instatus.com) - 10 秒获得美观的状态页。永久免费，订阅者和团队不限。
  * [isitdownstatus.com](https://isitdownstatus.com) – 免费公共 JSON API，返回 500 多个热门服务（GitHub、Stripe、AWS 等）的实时状态。无需认证，启用 CORS。
  * [LastPing](https://lastping.dev) - 面向 AI 智能体、cron 作业和 CI 的死人开关。个人免费，监控项和目标不限。让 AI 智能体为包括自己在内的一切构建监控。
  * [linkok.com](https://linkok.com) - 在线死链检查器，100 页以内的小网站免费，开源项目完全免费。
  * [loader.io](https://loader.io/) - 免费负载测试工具（有限制）
  * [LogFunnel](https://logfunnel.com) - 应用和后台作业的事件跟踪与告警。免费计划：每月 3,000 个事件、7 天历史、1 个告警渠道（Slack、Discord、Telegram 或 webhook）、7 天漏斗。
  * [MarionetteOps.com](https://www.marionetteops.com/) - 服务器监控、公共状态页和服务正常运行时间监控。
  * [Middleware.io](https://middleware.io/) - Middleware 可观测性平台提供应用和技术栈的完整可见性，让你大规模监控和诊断问题。面向开发者社区的永久免费计划：最多 100 万条日志事件的日志监控，最多 2 台主机的基础设施监控和 APM。
  * [Monitorable](https://monitorable.io) - 面向 Linux（裸机、虚拟机、LXC）的服务器健康监控：主机和 Docker 指标、systemd 服务和 SMART 磁盘健康，带告警，OpenTelemetry Collector 代理。3 台服务器免费，无需绑卡。
  * [MonitorMonk](https://monitormonk.com) - 极简正常运行时间监控，带美观状态页。永久免费计划提供 10 个网站或 API 端点的 HTTPS、关键词、SSL 和响应时间监控，并提供 2 个仪表盘/状态页。
  * [netdata.cloud](https://www.netdata.cloud/) - Netdata 是采集实时指标的开源工具。产品在不断成长，也可在 GitHub 上找到！
  * [newrelic.com](https://www.newrelic.com) - New Relic 可观测性平台，帮助工程师打造更完美的软件。从单体到无服务器，你可以插桩一切，然后分析、排障和优化整个软件栈。免费层提供每月 100GB 免费数据摄入、1 个免费全权限用户，基础用户免费不限。
  * [OnlineOrNot.com](https://onlineornot.com/) - OnlineOrNot 为网站和 API 提供正常运行时间监控，为 cron 作业和定时任务提供监控。另提供状态页。前 5 个检查免费，3 分钟间隔。免费层通过 Slack、Discord 和邮件告警。
  * [OntarioNet.ca CN Test](https://cntest.ontarionet.ca) - 检查网站是否被中国防火长城封锁。通过对比中国服务器与美国服务器检测到的 DNS 结果和 ASN 信息，识别 DNS 污染。
  * [OpenUptime](https://openuptime.app) - 托管正常运行时间监控和状态页。免费层含 3 个活跃监控项，5 分钟检查间隔，每月 26,000 次检查和 100 封邮件，30 天检查历史。
  * [pagecrawl.io](https://pagecrawl.io/) - 监控网站变更，最多 6 个监控项免费，每日检查。
  * [pagertree.com](https://pagertree.com/) - 简洁的告警和值班管理界面。最多 5 个用户免费。
  * [phare.io](https://phare.io/) - 正常运行时间监控，最多 100,000 个事件免费，项目不限、状态页不限。
  * [pingbreak.com](https://pingbreak.com/) - 现代正常运行时间监控服务。检查不限数量 URL，通过 Discord、Slack 或邮件获取宕机通知。
  * [Pingmeter.com](https://pingmeter.com/) - 5 个正常运行时间监控项，10 分钟间隔。监控 SSH、HTTP、HTTPS 和任意自定义 TCP 端口。
  * [pingpong.one](https://pingpong.one/) - 带监控的高级状态页平台。免费层含 1 个可自定义的公共状态页，带 SSL 子域名。开源项目和非营利组织可免费使用 Pro 计划。
  * [PingWise](https://pingwise.com/) - 基于法定人数（quorum）的正常运行时间监控，使用 6 大洲的 15 个探针。按积分计费，每月 650,000 次免费检查（相当于 75 个免费监控项按 5 分钟检查）。无需信用卡，用户不限。
  * [Prismix](https://prismix.dev) - 免费 REST API（GET /api/v1/statuses），返回 OpenAI、Anthropic、Gemini、Mistral 等 75 多个 AI 服务的实时运行状态。无需认证。[有免费层，Pro 版 10 美元/月]
  * [Pulsetic](https://pulsetic.com) - 10 个监控项、6 个月正常运行时间/日志历史、不限状态页和自定义域名！永久免费，邮件告警不限。无需信用卡。
  * [RealUptime](https://realuptime.io) - 来自 4 个区域、每 3 分钟一次的正常运行时间检查，带 100 订阅者的公共状态页，以及 API、CLI、Terraform 和 MCP 访问。10 个监控项免费，允许商业用途，无需绑卡。
  * [Relvato](https://www.relvato.com) - 持续网站监控——每次代码更新后，Relvato 重新检查你站点的所有关键指标（性能、关键用户旅程、视觉设计、安全、SEO、法律合规、无障碍等）。1 个站点免费，无需绑卡。另提供 MCP。
  * [robusta.dev](https://home.robusta.dev/) - 基于 Prometheus 的强大 Kubernetes 监控。自带 Prometheus 或安装一体化套件。免费层最多 20 个 Kubernetes 节点。通过 Slack、Microsoft Teams、Discord 等告警。集成 PagerDuty、OpsGenie、VictorOps、DataDog 等众多工具。
  * [Runframe](https://runframe.io/) - 值班告警、事件管理和公共/私有状态页。免费计划最多 5 个用户、1 个团队、1 个值班排班、基础状态页、事件生命周期和 Slack 原生事件响应。
  * [SearchVitals](https://searchvitals.com) - 实时 Core Web Vitals（INP/LCP/CLS）诊断、正常运行时间监控和爬虫访问测试。免费计划含 5 个正常运行时间检查（10 分钟间隔）和免费在线审计工具。
  * [Servervana](https://servervana.com) - 支持大型项目和团队的高级正常运行时间监控。提供 HTTP 监控、基于浏览器的监控、DNS 监控、域名监控、状态页等。免费层含 10 个 HTTP 监控项、1 个 DNS 监控项和 1 个状态页。
  * [Simple Observability](https://simpleobservability.com) - 统一平台的强大服务器监控，指标和日志兼备，无需复杂配置。1 台服务器免费。
  * [sitesure.net](https://sitesure.net) - 网站和 cron 监控——2 个监控项免费
  * [skylight.io](https://www.skylight.io/) - 前 100,000 次请求免费（仅限 Rails）
  * [statuscake.com](https://www.statuscake.com/) - 网站监控，测试不限免费（有限制）
  * [statusgator.com](https://statusgator.com/) - 状态页监控，3 个监控项免费
  * [superlog.sh](https://superlog.sh/) - 开源 OpenTelemetry 可观测性（trace、日志和指标），带 AI 智能体事件调查。免费层每月 100 万 span、500 万条日志、1000 万个指标点，30 天保留，无需信用卡。完全开源可自托管。
  * [SweetUptime](https://dicloud.net/sweetuptime-server-uptime-monitoring/) - 服务器监控、正常运行时间监控、DNS 和域名监控。免费监控 10 台服务器、10 个正常运行时间、10 个域名。
  * [syagent.com](https://syagent.com/) - 非商业用途免费的服务器监控服务，告警和指标。
  * [The Network Tools](https://thenetworktools.com) - 自动化域名和网络基础设施监控：定时 DNS 健康、SSL 证书到期和邮件安全（SPF/DKIM/DMARC）检查，带公共 API 和 MCP 服务器。免费层含 3 个受监控域名、webhook 和每分钟 100 次 API。
  * [TrustComponent Monitoring](https://www.trustcomponent.com/en/products/monitoring) 提供 10 个免费监控项，每 5 分钟 HTTP、ping 或 TCP 检查，另含 1 个托管状态页。
  * [UptimeObserver.com](https://uptimeobserver.com) - 获得 20 个正常运行时间监控项，5 分钟间隔和可自定义状态页——商业用途也可。通过邮件和 Telegram 享受不限实时通知。起步无需信用卡。
  * [uptimetoolbox.com](https://uptimetoolbox.com/) - 5 个网站免费监控，3 分钟间隔，公共状态页。
  * [Wachete](https://www.wachete.com) - 监控 5 个页面，每 24 小时检查。
  * [Watchgoose](https://watchgoose.com) - 面向定时任务、备份和后台作业的 cron 作业和心跳监控及状态页，提供 MCP 服务器。免费层：10 个检查、200 条 ping 日志、邮件/聊天/webhook 告警，无需信用卡。符合条件的开源项目有开源支持计划。
  * [Xitoring.com](https://xitoring.com/) - 正常运行时间监控：20 个免费；Linux 和 Windows 服务器监控：5 个免费；状态页：1 个免费——移动应用、多通知渠道等更多功能！
  * [UptimeRobot](https://uptimerobot.com/) - 面向业余项目的免费正常运行时间监控。含 50 个监控项，5 分钟检查间隔，支持 HTTP、ping、端口和关键词监控。
  * [Pingaroo](https://pingaroo.dev/) - 1 个网站、2 个 URL，15 分钟间隔的正常运行时间检查，SSL/DNS/域名检查，邮件告警，无需信用卡。
  * [ViewMend](https://viewmend.com/) - 网站变更监控：按计划检查页面，展示文本、布局和 SEO 字段的变化，前后对比并排展示。免费计划：1 个站点、每日检查 3 个页面、1 个页面的正常运行时间监控、90 天历史，无需信用卡。

**[⬆️ 返回目录](#目录)**

## 崩溃与异常处理

  * [Axiom](https://axiom.co/) - 存储最多 0.5TB 日志，保留 30 天。含 Vercel 等平台集成、高级数据查询和邮件/Discord 通知器。
  * [Bugsink](https://www.bugsink.com/) - 兼容 Sentry SDK 的错误跟踪。托管免费计划含 1 个用户、每月最多 15,000 条入站错误。自托管也免费。
  * [bugsnag.com](https://www.bugsnag.com/) - 初始试用后每月最多 2,000 条错误免费
  * [CatchJS.com](https://catchjs.com/) - JavaScript 错误跟踪，带截图和点击轨迹。开源项目免费。
  * [elmah.io](https://elmah.io/) - 面向 Web 开发者的错误日志和正常运行时间监控。开源项目免费 Small Business 订阅。
  * [Embrace](https://embrace.io/) - 移动应用监控。小团队免费，每年最多 100 万用户会话。
  * [Everframe](https://everframe.dev/) - Everframe 是集 Bug 跟踪、崩溃收集、AI 分诊、报告者对话和看板于一体的平台——适用于移动、Web、TV 和 Roku 应用。免费层含 1000 个月活跃安装，Bug 和崩溃报告不限、应用和席位不限、全部 SDK，每月 50 份报告的 AI 分诊。
  * [exceptionless](https://exceptionless.com) - 实时错误、特性、日志报告等。每月 3000 个事件/1 个用户免费。开源，易于自托管不限使用。
  * [GlitchTip](https://glitchtip.com/) - 简单的开源错误跟踪。兼容开源 Sentry SDK。每月 1000 个事件免费，或自托管无限制
  * [honeybadger.io](https://www.honeybadger.io) - 异常、正常运行时间和 cron 监控。小团队和开源项目免费（每月 12,000 条错误）。
  * [Jam](https://jam.dev) - 一键生成开发者友好的 Bug 报告。免费计划 jam 不限。
  * [measure.sh](https://measure.sh/) - 移动应用监控，含错误、性能跟踪和会话回放。每月 5GB 数据免费。自托管无限制。
  * [memfault.com](https://memfault.com) - 云端设备可观测性和调试平台。[Nordic](https://app.memfault.com/register-nordic)、[NXP](https://app.memfault.com/register-nxp) 和 [Laird](https://app.memfault.com/register-laird) 设备 100 台免费。
  * [RealUptime Errors](https://realuptime.io/errors) - 兼容 Sentry SDK 的错误跟踪。每月 10,000 个事件免费，保留 14 天；超出上限后事件被拒绝并计数，绝不计费。
  * [rollbar.com](https://rollbar.com/) - 异常和错误监控，免费计划每月 5,000 条错误、用户不限、保留 30 天
  * [Semaphr](https://semaphr.com) - 面向移动应用的免费一体化紧急停用开关。
  * [sentry.io](https://sentry.io/) - Sentry 实时跟踪应用异常，有小型免费计划。每月 5000 条错误/1 个用户免费，自托管不限使用
  * [Vinktar](https://vinktar.com/) - 错误跟踪和产品分析合二为一，由你的编码智能体通过 MCP 配置和查询。每月 100 万个事件和 5 万条错误免费，无需绑卡。

**[⬆️ 返回目录](#目录)**

## 搜索

  * [algolia.com](https://www.algolia.com/) - 托管搜索方案，容错拼写、相关性排序和 UI 库，轻松打造搜索体验。免费 "Build" 计划含 100 万文档、每月 1 万次搜索。另免费提供[开发者文档搜索](https://docsearch.algolia.com/)。
  * [bonsai.io](https://bonsai.io/) - 免费 1GB 内存和 1GB 存储
  * [searchly.com](https://www.searchly.com/) - 免费 2 个索引和 20MB 存储

**[⬆️ 返回目录](#目录)**

## 教育与职业发展

  * [BylineCV](https://bylinecv.com/) - 表单式简历和求职信构建器，通过 ATS 筛选，所有版本集中管理。核心简历构建、导出和存储永久免费，AI 有每日限额。
  * [Cisco Networking Academy](https://netacad.com/) - 提供网络安全、网络和 Python 等主题的免费认证对齐课程。
  * [CloudCertPrep](https://cloudcertprep.io) - 免费开源的 AWS 认证模拟考试，CLF-C02 含 1,050 多道题。支持计时模考、分领域练习、间隔重复和进度跟踪。
  * [CodeTrain](https://codetrain.ai) - AI 编程导师，在你自己的代码库上教学，绝不替你写代码。免费层：每月 10 节浏览器内课程，Python/JS 在客户端运行，无需绑卡。
  * [DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/) - 行业顶尖专家的免费短课程，一小时以内上手最新生成式 AI 工具和技术。
  * [DevOpsLesson](https://devopslesson.com/) - 免费 DevOps 教程、速查表、排障指南、路线图、面试准备和 DevOps 工具：Dockerfile Linter、K8S YAML 生成器、正则测试器。
  * [DevNet Academy](https://devnet-academy.com/) - 面向 Cisco DevNet Expert/CCIE Automation 认证的免费自主进度培训。涵盖 Python Click 和 Flask-RESTx。
  * [Django-tutorial.dev](https://django-tutorial.dev) - 免费在线指南，把 Django 作为第一个框架来学习，并为用户撰写的文章提供免费 dofollow 外链。
  * [edX](https://www.edx.org/) - 提供哈佛、MIT 等 250 所顶尖机构的 4,000 多门免费在线课程，专注计算机科学、工程和数据科学。
  * [Exercism](https://exercism.org) - 免费开源的编程教育，覆盖 75 多种编程语言，带真人辅导。非营利组织。
  * [免费专业简历模板与编辑器](https://www.overleaf.com/latex/templates/tagged/cv) - 免费平台，大量资深专业人士的简历模板，可直接克隆、完整编辑和下载，ATS 优化。
  * [FreeCodeCamp](https://www.freecodecamp.org/) - 开源平台，提供数据分析、信息安全、Web 开发等免费课程和认证。
  * [Full Stack Open](https://fullstackopen.com/en/) - 免费大学级现代 Web 开发课程，涵盖 React、Node.js、GraphQL、TypeScript 等。完全在线、自主进度。
  * [Interactive CV](https://interactive-cv.com) - AI 驱动的简历构建器，实时编辑和 ATS 优化。免费层含自动转换简历为高级模板（Harvard、Europass）、PDF 导出、带不限职位洞察的求职跟踪器，以及带聊天/语音功能的简历分享。
  * [Khan Academy](https://www.khanacademy.org/computing/computer-programming) - 免费在线指南，学习基础和高级 HTML/CSS、JavaScript 和 SQL。
  * [LabEx](https://labex.io) - 通过交互式实验和真实项目，培养 Linux、DevOps、网络安全、编程、数据科学等技能。
  * [MIT OpenCourseWare](https://ocw.mit.edu/) - MIT OpenCourseWare 在线发布 2,500 多门 MIT 课程的材料，向全球学习者和教育者免费分享知识。YouTube 频道见 [@mitocw](https://www.youtube.com/@mitocw/featured)
  * [Ralue](https://ralue.app) - 集中式职业档案，同步 LinkedIn、GitHub、Credly、WordPress 和 Jira，支持按职位分支简历、AI 职位匹配、文档编辑助手、求职信，以及基于文档引擎的 PDF/Word 导出（非 canvas）。免费层含 1 份无水印活跃简历、5 个模板和 AI 积分。
  * [Reactive Resume](https://rxresu.me) - 免费开源简历构建器，数十个模板。导出 PDF、DOCX，还可提供简历的公开分享链接（可选）。
  * [Roadmap.sh](https://roadmap.sh) - 免费学习路线图，覆盖从区块链到 UX 设计的开发方方面面。
  * [SharpSkill](https://sharpskill.dev/) - 技术面试准备平台的免费层，含 20 种技术的速查表、闪卡、测试和代码评审练习，另有按技术和国家划分的公开就业市场数据。
  * [TCM Academy Free Tier](https://tcm-sec.com/academy/tcm-academy-free-tier/) - 免费完整六课程层，面向 IT 初学者，超过 40 小时培训。
  * [The Odin Project](https://www.theodinproject.com/) - 免费开源平台，课程专注 JavaScript 和 Ruby 的 Web 开发。
  * [W3Schools](https://www.w3schools.com/) - 提供 HTML、CSS、JavaScript 等 Web 开发技术的免费教程。
  * [WebTerm Learn](https://learn.webterm.app) - 在浏览器模拟终端中学习 Linux 终端、Git 和 Vim。全部 129 节课免费；每门课的第一节无需账号。

**[⬆️ 返回目录](#目录)**

## 电子邮件

  * [Unitpost](https://www.unitpost.com/) - AI 优先的事务与营销邮件服务。免费层：每月 5,000 封、每天 200 封、10,000 联系人、5 个域名。无需信用卡。提供 SDK、MCP 和 REST API。
  * [10minutemail](https://10minutemail.com) - 免费临时邮箱，用于测试。
  * [AhaSend](https://ahasend.com) - 事务邮件服务，每月 1000 封免费，免费计划含不限域名、团队成员、webhook 和消息路由。
  * [AliasMail](https://aliasmail.space/) - 保护隐私的邮件转发和别名服务，带 HMAC-SHA256 签名 webhook 和自定义别名。免费层含永久邮件转发、自定义别名和 webhook 集成，无需信用卡。
  * [addy.io](https://addy.io) - 开源匿名邮件转发，免费创建不限数量邮箱别名
  * [anon.li Alias](https://anon.li/alias) - 开源匿名邮箱别名/转发方案，带 PGP 加密、回复能力，免费计划含 10 个随机别名和 1 个自定义别名，附开发者 API 和 CLI。
  * [Antideo](https://www.antideo.com) - 免费层每小时 10 次 API 请求，用于邮箱验证、IP 和手机号验证。无需信用卡。
  * [Anypost](https://anypost.com) - 事务和广播邮件 API。每月 3,000 封免费，之后低至每千封 8 美分
  * [Atomic Mail](https://atomicmail.ai) - 为 AI 智能体打造的邮箱，完全免费。编程式创建收件箱、自定义域名，基于开放 JMAP 标准（RFC 8620/8621）完整收发；提供托管 MCP 服务器。真正的邮箱服务，非一次性/临时邮箱。
  * [automasend](https://automasend.com) - 自定义域名邮件转发到 Gmail、Outlook、Slack、Discord、Telegram、Microsoft Teams 和 HMAC-SHA256 webhook。免费层含 2 个自定义域名、不限别名、每月 1,000 封转发邮件和双向掩码回复代理。
  * [Brevo](https://www.brevo.com/) - 每月 9,000 封、每天 300 封免费
  * [Alias Email](https://alias.email) - 免费 10 个 Bump 邮箱地址、1 个自定义域名
  * [Burnermail](https://burnermail.io/) - 免费 5 个 Burner 邮箱地址、1 个邮箱、7 天邮箱历史
  * [Buttondown](https://buttondown.com/) - 新闻简报服务。最多 100 订阅者免费
  * [Canny Pigeons](https://cannypigeons.com/) - DMARC 监控平台，带 DNS 漂移告警、IP 威胁情报，用户不限。首个域名免费——无需信用卡。
  * [Conduit](https://conduit.email/) - 将入站邮件转为 webhook，用邮件触发你的 API。服务完全免费。
  * [Contact.do](https://contact.do/) - 一个链接里的联系表单（联系表单版的 bitly）
  * [debugmail.io](https://debugmail.io/) - 面向开发者的易用测试邮件服务器
  * [disban.io](https://disban.io/) - 保护用户注册免受一次性邮箱侵害，或验证邮箱是否来自一次性服务。每月 2000 次检查积分免费，无需信用卡。
  * [dkimvalidator.com](https://dkimvalidator.com/) - 测试邮件的 DNS/SPF/DKIM/DMARC 配置是否正确，roundsphere.com 提供的免费服务
  * [DMARCmetric](https://dmarcmetric.com/) - DMARC 报告监控，带命名发送源、SPF/DKIM 对齐和通俗英文摘要。1 个域名免费：每月 10,000 条消息、30 天历史、邮件告警，无需信用卡。
  * [DNSExit](https://dnsexit.com/) - 你的域名下最多 2 个邮箱地址免费，100MB 存储。支持 IMAP、POP3、SMTP、SPF/DKIM。
  * [DomainCanary](https://domaincanary.com) - DMARC 强制执行服务，保护你的域名免受邮件伪造。首个域名免费，90 天报告详情，分步策略由你自行发布。
  * [eForward](https://eforward.com) - 自定义域名邮件转发。免费计划含 1 个域名、1 个邮箱、10 个别名（含 catch-all）、catch-all，以及从别名回复/发送（每天最多 5 个新收件人）。无需信用卡。
  * [Email Spam Tester](https://email-spam-tester.com/) - 测试邮件的技术部分、内容、链接权威度和综合评分。还测试邮件会落在哪里：收件箱、垃圾邮件或推广。在 Gmail、GMX、Yahoo、AOL 等邮箱上做收件箱测试。免费使用，无需绑卡或注册。也可通过 API 和 MCP 使用。
  * [EmailGuard](https://emailguard.lazrek.com/) - 通过简单 API 拦截一次性邮箱、捕获拼写错误、验证 MX 记录。每月 100 次请求免费。
  * [EmailJS](https://www.emailjs.com/) - 这不是完整的邮件服务器，只是一个邮件客户端，可直接从客户端发邮件而不暴露凭证。免费层每月 200 次请求、2 个邮件模板、请求最大 50KB、联系人历史有限。
  * [EmailLabs.io](https://emaillabs.io/en) - 每月免费发送最多 9,000 封邮件，每天最多 300 封。
  * [EmailQo Email Infrastructure Grader](https://emailqo.com/email-grader) - 免费邮件基础设施评分器，检查 SPF、DKIM、DMARC 和邮件服务器配置。为任意域名打出百分制分数。无需注册。
  * [EmailOctopus](https://emailoctopus.com) - 最多 2,500 订阅者、每月 10,000 封邮件免费
  * [Emailvalidation.io](https://emailvalidation.io) - 每月 100 次免费邮箱验证
  * [Emitlo](https://emitlo.com) - 每月 12,000 封邮件免费，邮件 API 和 SMTP，支持 SPF/DKIM/DMARC，无需信用卡。
  * [EtherealMail](https://ethereal.email) - Ethereal 是假 SMTP 服务，主要面向 Nodemailer 和 EmailEngine 用户（但不限于）。完全免费的"反事务"邮件服务，消息永远不会被投递。
  * [FlatInbox](https://flatinbox.com) - 你自己域名上的免费企业邮箱：每月发送 500 封、接收 5,000 封，10GB 存储，团队成员、地址和域名不限。无需信用卡。
  * [forwardemail.net](https://forwardemail.net) - 自定义域名免费邮件转发。用你的域名创建和转发不限数量邮箱地址（**注意**：由于垃圾邮件问题，使用 .casa、.cf、.click、.email、.fit、.ga、.gdn、.gq、.lat、.loan、.london、.men、.ml、.pl、.rest、.ru、.tk、.top、.work 顶级域名需付费）
  * [FrostyVerify](https://frostyverify.com) - 邮箱验证，可通过 Web 应用、REST API 和 MCP 服务器使用 + 每月 1,000 次免费邮箱验证，无需绑卡
  * [Groundmail](https://groundmail.dev) - 事务邮件 API 和 SMTP 中继。每月 3,000 封免费（每天 100 封），3 个域名、3 个智能体邮箱，含入站邮件。
  * [Imitate Email](https://imitate.email) - 沙箱邮件服务器，用于在 build/QA 和 CI/CD 中测试邮件功能。免费账号永久每天 15 封邮件。
  * [ImprovMX](https://improvmx.com) - 免费邮件转发。
  * [Inboxes App](https://inboxesapp.com) - 每天创建最多 3 个临时邮箱，用完后在好用的 Chrome 扩展内删除。非常适合测试注册流程。
  * [inboxkitten.com](https://inboxkitten.com/) - 免费临时/一次性邮箱收件箱，邮件最多 3 天自动删除。开源可自托管。
  * [Is It Disposable](https://isitdisposable.com/) - 检测并拦截一次性邮箱地址。免费计划每月 250 次查询，无需绑卡。
  * [KaiMail](https://kaimail.net) - 自定义域名邮件转发，带 ARC/DKIM 签名。免费计划含 1 个域名、1 个邮箱、每月 300 封邮件、单封最大 1MB。另提供收件 webhook。开源项目有特别计划。
  * [mail-tester.com](https://www.mail-tester.com) - 测试邮件的 DNS/SPF/DKIM/DMARC 配置是否正确，每月 20 次免费。
  * [Mailpassed DMARC monitoring](https://mailpassed.com/monitor) - 用通俗英文解释 DMARC 报告的仪表盘。1 个域名永久免费，30 天视图和 13 个月报告历史，无需信用卡
  * [Maileroo](https://maileroo.com) - 面向开发者的 SMTP 中继和邮件 API。每月 5,000 封邮件、不限域名、免费邮箱验证、黑名单监控、邮件测试器等。
  * [mailcatcher.me](https://mailcatcher.me/) - 捕获邮件并通过 Web 界面展示。
  * [mailchannels.com](https://www.mailchannels.com) - 带 REST API 和 SMTP 集成的邮件 API，每月最多 3,000 封免费。
  * [UserCheck](https://www.usercheck.com) - 阻止用户用临时邮箱注册，每小时 120 次请求（约每月 86,400 次）
  * [Maildroppa](https://maildroppa.com) - 最多 100 订阅者，邮件和自动化不限，免费。
  * [MailerLite.com](https://www.mailerlite.com) - 每月 1,000 订阅者、12,000 封邮件免费
  * [MailerSend.com](https://www.mailersend.com) - 邮件 API、SMTP，事务邮件每月 500 封免费，每天 100 次 API 请求
  * [mailinator.com](https://www.mailinator.com/) - 免费公共邮件系统，可使用任意收件箱
  * [Mailjet](https://www.mailjet.com/) - 每月 6,000 封邮件免费（每日发送上限 200 封）
  * [Mailkube](https://mailkube.com/) - 面向开发者的邮件基础设施，每月 4,000 封免费，含不限域名
  * [mailsac.com](https://mailsac.com) - 临时邮件测试免费 API、免费公共邮件托管、出站捕获、邮件转 Slack/websocket/webhook（每月 1,500 次 API 限额）
  * [Mailtrap.io](https://mailtrap.io/) - 邮件 API 和 SMTP，每月 4,000 封免费，每天限 150 封。邮件营销含 500 联系人、每月 1,500 封。邮件沙箱含每月 50 封测试邮件、1 个沙箱、最多存储 10 封邮件。
  * [Mutant Mail](https://www.mutantmail.com/) - 免费 10 个邮箱 ID、1 个域名、1 个邮箱。所有邮箱 ID 共用一个邮箱。
  * [mxRaven](https://mxraven.com/) - 可编程入站邮件基础设施，带 webhook、转发和自动回复路由，另有持久拉取式事件流，无需公共端点即可消费邮件。免费层含每月 1,000 个出站和 1,000 个入站任务、1 个工作区、1 个域名。
  * [OneSignal](https://onesignal.com/) - 每月 10,000 封邮件，无需信用卡。
  * [Orbisearch](https://orbisearch.com) - 免费批量邮箱验证器，每天 100 次验证，无需注册。
  * [Parsio.io](https://parsio.io) - 免费邮件解析器（转发邮件、提取数据、发送到你的服务器）
  * [Pharos](https://pharos.email) - 面向开发者的事务邮件 API 和 SMTP 中继服务。每月 3,000 封免费。
  * [Plunk](https://useplunk.com) - 每月 3000 封邮件免费
  * [Postmark](https://postmarkapp.com/) - 每月 100 封邮件免费，DMARC 每周摘要不限。
  * [Proton Mail](https://proton.me/mail) - 免费安全邮箱服务，内置端到端加密。免费 1GB 存储。
  * [Reloop](https://reloop.sh) - 面向开发者的事务邮件 API 和 SMTP。免费计划：每月 3,000 封、每天 200 封、1 个自定义域名、1 个智能体收件箱。
  * [Resend](https://resend.com) - 面向开发者的事务邮件 API。每月 3,000 封、每天 100 封免费，3 个自定义域名。
  * [SendBridge Mail Tester](https://sendbridge.com/mail-tester) — 免费邮件可达性测试，无需注册。生成唯一收件箱地址，然后分析 SPF、DKIM、DMARC、Rspamd 垃圾评分、23 多个 RBL 黑名单、反向 DNS 和内容质量。测试不限，秒出结果，报告页可分享。
  * [Sender](https://www.sender.net) - 每月最多 15,000 封邮件、最多 2,500 订阅者
  * [Sendpulse](https://sendpulse.com) - 每月 500 订阅者、15,000 封邮件免费
  * [SendRaven](https://sendraven.ai) - SendRaven 提供事务邮件和智能体驱动对话的邮件 API，含入站回复和会话线程。免费层含每月 3,000 封出站邮件、联系人和入站回复不限，需绑卡。
  * [SendStreak](https://www.sendstreak.com/) - 邮件框架即服务，为你自己的 SMTP 服务器（如 AWS、Maileroo、Gmail）添加模板、自动化、历史等。每天最多 100 封免费，无时限。
  * [SimpleLogin](https://simplelogin.io/) - 开源可自托管的邮箱别名/转发方案。免费 10 个别名、带宽不限、回复/发送不限。教育工作者（学生、研究者等）免费。
  * [SMTPfast](https://smtpfa.st/) - SMTPfast 是面向开发者的简单邮件 API，免费层含每月 3,000 封、1 个域名、1,000 联系人，无需信用卡。
  * [Substack](https://substack.com) - 不限免费新闻简报服务。开始收费时才需付费。
  * [Suped](https://www.suped.com/) - 易用的 DMARC 监控平台。免费计划覆盖 1 个域名，每月最多 1,000 封邮件。
  * [Sweego](https://www.sweego.io/) - 面向开发者的欧洲事务邮件 API。每天 100 封免费。
  * [temp-mail.io](https://temp-mail.io) - 免费一次性临时邮箱服务，可同时多个邮箱并支持转发
  * [Temp-Mail.org](https://temp-mail.org/en/) - 临时/一次性邮箱生成器，使用多种域名。每次刷新页面邮箱地址都会更新。完全免费，服务无任何收费。
  * [TempMailDetector.com](https://tempmaildetector.com/) - 每月免费验证最多 200 个邮箱，判断邮箱是否为临时邮箱。
  * [turboSMTP](https://serversmtp.com) - SMTP 中继服务，每天 200 封或每月 6000 封免费，永久免费，无时限、无到期。Web API、SPF/DKIM 认证、退信管理、1 个发送域名、2 个 API key、2FA、工单和聊天支持，符合 GDPR。
  * [Tuta](https://tuta.com/) - 免费安全邮箱服务，内置端到端加密，无广告、无跟踪。免费 1GB 存储、1 个日历（Tuta 也有[付费计划](https://tuta.com/pricing)）。Tuta 部分[开源](https://github.com/tutao/tutanota)，可自托管。
  * [VaelMail](https://vaelmail.com) - 隐私优先的 Webmail，确定性 16 位账号密钥，零手机验证。免费层含 50MB 仅接收邮箱存储、不限子地址、持久 @vael.pw 别名，无需信用卡。
  * [Verifalia](https://verifalia.com/email-verification-api) - 实时邮箱验证 API，带邮箱确认和一次性邮箱检测；每天 25 次免费邮箱验证。
  * [VerificarEmails](https://www.verificaremails.com/en/) - 邮箱验证服务，可通过表单逐个验证、表单批量验证，或在 AI 服务中通过 API 或 MCP 验证。无需注册免费使用。
  * [verimail.io](https://verimail.io/) - 批量和 API 邮箱验证服务。每月 100 次免费验证
  * [Waitlio](https://waitlio.com/) - 面向产品发布的候补名单管理软件。创建品牌候补页、收集并验证邮件订阅者、用标签和分析管理注册。免费计划含每月 100 订阅者、1 个候补名单和 API 访问。
  * [Wraps](https://wraps.dev) - 部署到你自己 AWS 账号（SES）的邮件基础设施，带仪表盘。发送费用直接付给 AWS。免费计划覆盖 1 个 AWS 账号、域名和联系人不限。
  * [ZeroSMTP](https://github.com/msgwing/ZeroSMTP) - msgwing.com 域名上的免费 SMTP 中继，每天最多 200 封，无付费层。仅从共享 @msgwing.com 地址发送（无自定义域名）。提供 15 种语言的可运行代码示例，以及 Windows Server/Linux/网络打印机配置指南。

**[⬆️ 返回目录](#目录)**

## 特性开关管理平台

  * [Abby](https://www.tryabby.com) - 开源特性开关与 A/B 测试。配置即代码，提供完全类型化的 TypeScript SDK。与 Next.js、React 等框架深度集成。免费层慷慨，扩容价格便宜。
  * [ConfigCat](https://configcat.com) - ConfigCat 是以开发者为中心的特性开关服务，团队人数不限、支持出色、价格合理。免费计划支持最多 10 个开关、2 个环境、1 个产品，每月 500 万次请求。
  * [Featureflip](https://featureflip.io/) - Featureflip 是功能完备的特性开关平台，能通过自动提交 Pull Request 清理自身废弃的开关。免费计划含 10 个开关、2 个环境、1 个项目、3 个用户，且无用量上限。
  * [Flagpool](https://www.flagpool.io/en/) - 特性开关管理平台，主打简单易用。免费计划每月最多创建 10 个新开关，请求量和定向规则不限。
  * [Flagsmith](https://flagsmith.com) - 放心发布新功能；跨 Web、移动和服务端应用管理特性开关。可使用其托管 API、部署到自己的私有云，或本地运行。
  * [GrowthBook](https://growthbook.io) - 开源特性开关与 A/B 测试服务商，内置贝叶斯统计分析引擎。3 个用户以内免费，特性开关和实验数量不限。
  * [Rollgate](https://rollgate.io) - 托管在欧盟的特性开关管理服务，支持定时发布、即时回滚和 A/B 测试，附带 12 种 SDK。免费计划每月最多 50 万次 API 请求、开关不限、3 名团队成员，无需信用卡。
  * [Statsig](https://www.statsig.com) - 强大的特性管理、A/B 测试、分析统计平台。免费计划慷慨：席位、开关、实验和动态配置均不限，每月支持最多 100 万个事件。

**[⬆️ 返回目录](#目录)**

## 字体

  * [Befonts](https://befonts.com/) - 提供多款独特字体，可用于个人或商业用途。
  * [Bunny](https://fonts.bunny.net) - 注重隐私的 Google Fonts 替代服务
  * [dafont](https://www.dafont.com/) - 该网站展示的字体归作者所有，属于免费软件、共享软件、演示版或公有领域。
  * [Everything Fonts](https://everythingfonts.com/) - 提供多种工具：@font-face、单位转换器、Font Hinter 和 Font Submitter。
  * [Font Squirrel](https://www.fontsquirrel.com/) - 授权可用于商业作品的免费字体。人工精选这些字体，并以易用的形式呈现。
  * [FontGet](https://www.fontget.com/) - 提供各类字体下载，并按标签整齐分类。
  * [fonts.xz.style](https://fonts.xz.style/) - 免费开源服务，通过 CSS 向网站交付字体族。
  * [Fontsensei](https://fontsensei.com/) - 由用户打标签的开源 Google 字体库，带 CJK（中日韩）字体标签。
  * [Fontshare](https://www.fontshare.com/) - 免费字体服务。专业级字体集合持续扩充，个人和商业用途 100% 免费。
  * [Google Fonts](https://fonts.google.com/) - 大量免费字体，通过下载或链接 Google CDN 即可快速便捷地安装到网站。

**[⬆️ 返回目录](#目录)**

## 表单

  * [Backforms](https://backforms.com) - 多渠道无头表单后端，免费计划每月 300 次提交、垃圾信息防护，并可通过 WhatsApp（自带密钥）、Telegram、Discord 和邮件即时提醒。
  * [BootForm](https://bootform.com/) - 面向构建者的表单后端。免费计划：每月 250 次提交，表单不限。支持邮件和 Discord 通知、蜜罐/CAPTCHA，并提供 MCP 服务器，让 AI 编码代理可以创建和配置表单、管理提交。
  * [FabForm](https://fabform.io/) - 面向聪明开发者的表单后端平台。免费计划每月允许 250 次表单提交。界面友好现代，可与 Google Sheets、Airtable、Slack、邮件等集成。
  * [Feathery](https://feathery.io) - 强大且对开发者友好的表单构建器。可构建注册登录、用户引导、支付流程、复杂金融申请等。免费计划每月最多 250 次提交、5 个活跃表单。
  * [feedback.fish](https://feedback.fish/) - 免费计划可收集共 25 条反馈。提供 React 和 Vue 组件，易于集成。
  * [FluidForms](https://fluidforms.ai/) - 带 AI 驱动逻辑的表单构建器与后端。免费计划含每月 100 条回复、不限表单（含 AI 创建的表单）、Webhook 和嵌入。
  * [Form.taxi](https://form.taxi/) - HTML 表单提交端点。带通知、垃圾信息拦截和符合 GDPR 的数据处理。基础用途免费。
  * [Formboost.app](https://formboost.app) - 开发者优先的表单后端，提供简单 HTTP 端点、每月 500 次免费提交、垃圾信息防护、邮件通知，内置 Slack、Discord 和 Telegram 集成。无需后端。
  * [Formcarry.com](https://formcarry.com) - HTTP POST 表单端点，免费计划每月允许 100 次提交。
  * [Formester.com](https://formester.com) - 在网站上分享和嵌入外观独特的表单——创建表单数量不限，功能也不受计划限制。每月免费获得最多 100 次提交。
  * [Formgong](https://formgong.com/) - 面向生成式网站的多语言表单后端，满足联系表单等需求。免费层：每月 250 次提交，邮件和 Telegram 通知。
  * [Forminit](https://forminit.com/) - 面向网站和应用的无头表单后端。免费计划含每月 250 次提交、文件上传（100MB 存储）、服务端校验和垃圾信息防护。可用 AI 对提交分类、用表单分析追踪趋势，并通过邮件、Slack、Discord 或 Webhook 自动通知。还包含条件工作流、Zapier 集成和 CSV 导出。
  * [FormKeep.com](https://www.formkeep.com/) - 表单不限，每月 50 次提交，带垃圾信息防护、邮件通知，以及可导出 HTML 的拖拽设计器。附加功能包括自定义字段规则、团队，以及 Google Sheets、Slack、ActiveCampaign 和 Zapier 集成。
  * [Formkove](https://formkove.com/) - 面向 HTML 和 JS 表单的后端，带 AI 垃圾信息过滤、蜜罐和 Turnstile 支持、邮件通知、CSV 导出和托管 MCP 服务器。免费层含每月 300 次提交，另有 50 次提交的 AI 标签、路由和集成（Slack、Teams、Discord、Sheets、Webhook 等）试用额度。
  * [Form Plume](https://formplume.com) - Form Plume 是面向 HTML 和 JavaScript 表单的后端。一个端点即可获得垃圾信息过滤、邮件通知、文件上传、Webhook 和整洁的收件箱。每月 500 次提交免费。
  * [Formlane](https://smallwerk.com/formlane) - Formlane 是面向静态网站、建站工具或 AI 构建应用的表单后端。一个端点即可获得带回复地址的邮件通知、无验证码的垃圾信息过滤和 CSV 导出。所有提交存储在法兰克福。免费计划：每月 250 次提交，非试用。
  * [formlets.com](https://formlets.com/) - 在线表单，每月单页表单数量不限、100 次提交、邮件通知。
  * [forms.app](https://forms.app/) - 创建在线表单，具备条件逻辑、自动分数计算和 AI 等强大功能。免费计划可收集最多 100 条回复，可嵌入网站或通过链接使用。
  * [formspark.io](https://formspark.io/) - 表单转邮件服务，免费计划表单不限、每月 250 次提交，有客服团队支持。
  * [Formspree.io](https://formspree.io/) - 通过 HTTP POST 请求发送邮件。免费层每个表单每月限 50 次提交。
  * [Formsubmit.co](https://formsubmit.co/) - 为 HTML 表单提供简易端点。永久免费，无需注册。
  * [FormTango](https://formtango.com) - 面向静态站点和 AI 构建应用的表单后端。免费计划：每月 100 次提交、表单不限、垃圾信息过滤和邮件通知。可通过 API 创建端点，无需账号。
  * [Formware.io](https://formware.io/) - 无需编程，几秒内创建完全响应式、引人入胜的表单，并免费收集不限数量的回复！
  * [HeroTofu.com](https://herotofu.com/) - 带机器人检测和加密归档的表单后端。通过界面将提交转发到邮件、Slack 或 Zapier。使用你自己的前端，无需服务端代码。免费计划表单不限、每月 100 次提交。
  * [HeyForm.net](https://heyform.net/) - 拖拽式在线表单构建器。免费层可创建不限表单、收集不限提交。附带预置模板、反垃圾信息和 100MB 文件存储。
  * [Jotform.com](https://jotform.com/) - 免费创建在线表单、收集提交、接受付款、自动化工作流，并用内置电子签名完成文档签署。免费计划含 5 个表单、每月 100 次提交、10 份电子签署文档、10 次支付提交等。
  * [Kwes.io](https://kwesforms.com/) - 功能丰富的表单端点，非常适合静态站点。免费计划含最多 1 个网站、每月最多 50 次提交。
  * [Lucid Forms](https://lucidforms.co/) - 面向网站的表单端点。无需构建后端，即可为任何 HTML、JS 框架或无代码站点添加可用的联系表单。免费计划含每月 250 次提交、邮件通知、智能垃圾信息过滤和 Google Sheets 集成。
  * [Makeform](https://www.makeform.ai/) - 对话式表单构建器。免费版表单和提交均不限。99% 的功能免费，包括添加 Logo、条件逻辑、文件上传、支付、集成和 Webhook。Pro 计划（19 美元/月）可去除 Makeform 品牌标识、使用自定义域名和团队功能。Business 计划（59 美元/月）提供 RBAC、邮箱验证和单点登录（SSO）。
  * [Nisuform](https://nisuform.com) - 简单、易用、安全的表单后端，适用于任何网站，配有精美表单模板和直观的表单构建器。通过 MCP 支持 AI。免费计划含 100 次免费提交、垃圾信息防护和 Turnstile。
  * [Pageclip](https://pageclip.co/) - 免费计划允许 1 个站点、1 个表单、每月 1,000 次提交。
  * [SimplePDF.eu](https://simplepdf.eu/embed) - 在网站上嵌入 PDF 编辑器，把任何 PDF 变成可填写表单。免费计划 PDF 数量不限，每份 PDF 3 次提交。
  * [smartforms.dev](https://smartforms.dev/) - 强大易用的网站表单后端，永久免费计划含每月 50 次提交、250MB 文件存储、Zapier 集成、CSV/JSON 导出、自定义跳转、自定义响应页、Telegram 和 Slack 机器人、单条邮件通知。
  * [staticforms.dev](https://www.staticforms.dev/) - 免费轻松集成 HTML 表单，无需任何服务端代码。用户提交表单后，表单内容会以邮件发送到你注册的地址。
  * [Survicate](https://survicate.com/) - 用一个工具汇聚所有渠道的反馈并发送后续问卷。用 AI 自动分析反馈、提炼洞察。免费提供邮件、网站、产品内或移动端问卷、AI 问卷创建器，每月 25 条回复。
  * [Tally.so](https://tally.so/) - 99% 的功能免费。免费层提供：不限表单、不限提交、邮件通知、表单逻辑、收款、文件上传、自定义感谢页等。
  * [Typeform.com](https://www.typeform.com/) - 在网站上嵌入设计精美的表单。免费计划每个表单仅允许 10 个字段、每月 100 条回复。
  * [Vidhook](https://vidhook.io/) - 用体验愉悦、回复率高的问卷收集反馈。免费计划含 1 个活跃问卷、每份问卷 25 条回复和可定制模板。
  * [WaiverCat](https://waivercat.com) - 带 REST API 的电子签名平台，可通过 Webhook 接收通知。免费计划会给签署文档加水印，但信封和签名数量不限。
  * [Web3Forms](https://web3forms.com) - 面向静态和 JAMStack 网站的联系表单，无需编写后端代码。免费计划表单不限、域名不限、每月 250 次提交。
  * [whatayarn](https://whatayarn.com/) - 在线表单构建器。免费版表单和回复不限（须遵守合理使用原则）。
  * [Wufoo](https://www.wufoo.com/) - 快速创建可用于网站的表单。免费计划每月限 100 次提交。
  * [FormNX](https://FormNX.com/) - 免费创建不限表单、获得不限提交。可使用 1000+ 专业制作的表单模板，或从零创建表单。提供邮件通知、表单逻辑、收款、文件上传、自定义感谢页等功能。

**[⬆️ 返回目录](#目录)**

## 生成式AI

  * [Arize AX](https://arize.com/) - AI 可观测性与评估平台，帮助团队理解、评估并持续改进 AI 代理和应用。免费计划含不限用户和评估、每月 2.5 万个 span 和 1GB 数据摄入、15 天保留期，以及 Signal（每月 10 个问题）。无需信用卡。可通过 Arize Phoenix 开源自托管。
  * [Braintrust](https://www.braintrustdata.com/) - 面向生成式 AI 的评估、提示词试验场和数据管理。免费计划每周最多 1,000 行私有评估数据。
  * [Clair](https://askclair.ai/) - 临床 AI 参考工具。学生可免费使用专业工具套件，包括开放检索、临床摘要、用药审查、药物相互作用、ICD-10 编码和抗菌药物管理。专业套件也提供免费试用。
  * [Claix](https://www.claix.dev/) - 面向 AI 代理的 SQL 防火墙与作用域数据库访问层，支持 MCP 和 REST，兼容 PostgreSQL、MySQL、MariaDB、SQL Server 和 SQLite。强制执行多租户行级读取（Retrieve）以及基于规则的写入检查与审批（Guards）。免费计划含每月 50 次 retrieve 调用、1,000 次 guard 检查、1 个数据库连接和 1 个工作区，无需信用卡。[#opensource](https://github.com/claix-dev/claix-core)
  * [Comet Opik](https://www.comet.com/site/products/opik/) - 在开发和生产全生命周期中评估、测试并发布 LLM 应用。[#opensource](https://github.com/comet-ml/opik/)
  * [evalship](https://evalship.com) - 捕捉 AI 提示词和回复中的问题：为每天发布 AI 功能提供简单的监控和评估。1 个私有仓库、2 个用户免费，每月 25 万个事件、30 天历史记录。公共仓库免费。
  * [Future AGI](https://futureagi.com) - 开源平台，用于评估、观测和改进 LLM 与 AI 代理应用，提供追踪、评估、模拟和护栏。免费层含 50GB 存储、2000 评估积分、每月 10 万次 AI 网关请求、100 万 token 文本代理模拟和 60 分钟语音模拟，项目和席位不限，自带密钥的 LLM 评审（LLM-as-judge）平台费用为 0。[#opensource](https://github.com/future-agi/future-agi)
  * [Gonka Broker](https://gonkabroker.com/) - OpenAI 兼容 API，通过去中心化的 Gonka.ai GPU 网络提供开源模型。每月 100 万+ 免费 token，易于与众多 AI 工具集成。
  * [Langfuse](https://langfuse.com/) - 开源 LLM 工程平台，帮助团队协作调试、分析和迭代 LLM 应用。永久免费计划含每月 5 万条观测记录和全部平台功能。[#opensource](https://github.com/langfuse/langfuse)
  * [LangWatch](https://langwatch.ai) - LLMOps 平台，帮助 AI 团队度量、监控和优化 LLM 应用的可靠性、成本效益和性能。借助强大的 DSPy 组件，让工程师与非技术团队无缝协作，微调生成式 AI 产品并推向生产。免费计划含全部平台功能、每月 1000 条追踪和 1 个工作流 DSPy 优化器。[#opensource](https://github.com/langwatch/langwatch)
  * [Latitude](https://latitude.so) - 开源（MIT）LLM 可观测性与评估平台，用于追踪、监控和评估生产环境中的 AI 代理。免费 Starter 计划含每月 2 万积分、30 天数据保留、席位不限。[#opensource](https://github.com/latitude-dev/latitude-llm)
  * [Lumenfall.ai](https://lumenfall.ai/) - AI 媒体网关，通过 OpenAI 兼容 API 统一接入主流图像生成模型。平台本身免费使用，零加价、无订阅费。多数模型的推理成本按供应商价格计费，但 FLUX.1 [schnell] FP8 对注册用户永久免费且不限量。内置故障转移和供应商容错。
  * [Maxim](https://www.getmaxim.ai) - LLM 评估与可观测性平台，带代理模拟和提示词试验场。免费层提供每月 1 万条日志，可通过自带密钥使用提示词试验场、模拟和评估。
  * [Mediaworkbench.ai](https://mediaworkbench.ai) - MediaWorkbench.ai 为 Azure OpenAI、DeepSeek 和 Google Gemini 模型提供 10 万免费字数，让用户使用代码生成、深度研究和图像创作等强大工具。
  * [onomeo](https://onomeo.com/) - Onomeo 用一个密钥接入数十种 AI 模型。以标准 OpenAI 格式直接接入 Cline、SillyTavern 或 Open WebUI 等工具。35 个模型完全免费（每用户每 5 小时 60 次请求，全体用户共享每 5 小时 450 次）。每日签到积分可使用 Claude、GPT 等大模型（有每日上限）。额外积分 5 美元/月起。目前处于公开测试阶段，偶有不稳定，适合轻度使用，尚不适合作为主力工具。欢迎随时反馈。
  * [OpenRouter](https://openrouter.ai/models?q=free) - 提供多种免费 AI 模型，包括 DeepSeek R1、V3、Llama 和 Moonshot AI。这些模型擅长自然语言处理，适合各种开发需求。注意免费模型有速率限制。此外 OpenRouter 也提供付费模型以满足更高级需求，例如 Claude、OpenAI、Grok、Gemini 和 Nova。
  * [Pollinations.AI](https://pollinations.ai/) - 简单易用的免费图像生成 AI，提供免费 API。无需注册或 API 密钥，有多种方式集成到网站或工作流。[#opensource](https://github.com/pollinations/pollinations)
  * [Portkey](https://portkey.ai/) - 生成式 AI 应用控制面板，配备可观测性套件和 AI 网关。每月免费发送并记录最多 10,000 次请求。
  * [ReportGPT](https://ReportGPT.app) - AI 驱动的写作助手。只要自带 API 密钥，整个平台免费使用。
  * [Respan](https://www.respan.ai/) - LLM 可观测性与网关，用一种格式接入 200+ 模型。免费计划含每月 10 万条日志、1,000 次评分、5 个数据集、2 个评估器和 10 个提示词，无需信用卡。
  * [telemetry.dev](https://telemetry.dev) - 基于 OpenTelemetry 的 AI/LLM 应用可观测性。追踪模型调用和工具步骤的 token、成本、延迟和错误；任何语言都可通过 HTTP 发送 OTLP，或使用 TypeScript SDK。免费计划含每月 10,000 个 span、7 天保留期、1 个项目和 2 个席位，无需信用卡。
  * [Transcript LOL](https://transcript.lol/) - 用 AI 将音频或视频转为文字，并用 LLM 生成摘要和其他洞察。免费层每天 2 次转录。可上传文件、录制语音笔记，或使用 YouTube、Instagram 等链接。免费版还支持 WhatsApp、Telegram，以及直接从 Google Drive、Dropbox、Box 和 OneDrive 等云存储导入文件。无需 API 密钥，注册即用。另有移动端、桌面端和 Chromebook 应用。
  * [Weflayr](https://weflayr.com/) - 为 LLM 应用按客户追踪 AI 成本与利润率。SDK 记录你对 OpenAI、Anthropic、Google 等供应商的调用，这类成本可观测性永久免费。使用自己的供应商 API 密钥时，OpenAI 兼容网关也免费。
  * [Zenable](https://zenable.io) - 用策略即代码（Policy as Code）构建的护栏，即时自动修正 Cursor、Windsurf、Copilot 等工具的输出，使其符合公司的质量与合规标准。免费层含每天 100 次 MCP 服务器工具调用，以及通过 GitHub App 每天 25 次免费自动 Pull Request 审查。

**[⬆️ 返回目录](#目录)**

## CDN与防护

  * [bootstrapcdn.com](https://www.bootstrapcdn.com/) - bootstrap、bootswatch 和 fontawesome.io 的 CDN
  * [CacheFly](https://portal.cachefly.com/signup/free2023) - 每月最多 5TB 免费 CDN 流量、19 个核心 PoP 节点、1 个域名和通用 SSL。
  * [cdnjs.com](https://cdnjs.com/) - 简单、快速、可靠，极致的内容分发。cdnjs 是免费开源的 CDN 服务，由 Cloudflare 提供支持，被超过 11% 的网站信赖。
  * [developers.google.com](https://developers.google.com/speed/libraries/) - Google Hosted Libraries 是面向最流行开源 JavaScript 库的内容分发网络
  * [Gcore](https://gcorelabs.com/) - 全球内容分发网络，每月免费 1TB 流量和 100 万次请求，另有免费 DNS 托管
  * [jsdelivr.com](https://www.jsdelivr.com/) - 免费、快速、可靠的开源 CDN。支持 npm、GitHub、WordPress、Deno 等。
  * [Microsoft Ajax](https://learn.microsoft.com/en-us/aspnet/ajax/cdn/overview) - Microsoft Ajax CDN 托管 jQuery 等流行第三方 JavaScript 库，让你轻松将它们加入 Web 应用
  * [Namecheap Supersonic](https://www.namecheap.com/supersonic-cdn/#free-plan) - 免费 DDoS 防护
  * [ovh](https://www.ovhcloud.com/en-ie/security/ssl-gateway/) - 免费 DDoS 防护和 SSL 证书
  * [PromoProxy](https://promoproxy.net/) - 免费云端安全 Web 网关。免费计划含最多 5 个用户、每天 1GB 流量。
  * [raw.githack.com](https://raw.githack.com/) - **rawgit.com** 的现代替代品，简单地用 Cloudflare 托管文件
  * [Skypack](https://www.skypack.dev/) - 100% 原生 ES Module 的 JavaScript CDN。每个域名每月 100 万次请求免费。
  * [statically.io](https://statically.io/) - 面向 Git 仓库（GitHub、GitLab、Bitbucket）、WordPress 相关资源和图片的 CDN
  * [Stellate](https://stellate.co/) - Stellate 是为 GraphQL API 打造的极速可靠 CDN，2 个服务以内免费。
  * [toranproxy.com](https://toranproxy.com/) - Packagist 和 GitHub 的代理，让 CD 永不失败。个人用途免费，1 名开发者，无支持
  * [UNPKG](https://unpkg.com/) - 为 npm 上的一切提供 CDN
  * [weserv](https://images.weserv.nl/) - 图片缓存与缩放服务。借助全球缓存实时处理图片。

**[⬆️ 返回目录](#目录)**

## PaaS平台即服务

  * [ampt.dev](https://getampt.com/) - Ampt 让团队在 AWS 上构建、部署和扩展 JavaScript 应用，无需复杂配置或管理基础设施。免费 Preview 计划含每小时 500 次调用、每天 2,500 次调用、每月 50,000 次调用。自定义域名仅限付费计划。
  * [anvil.works](https://anvil.works) - 只用 Python 开发 Web 应用。免费层应用数量不限，超时 30 秒。
  * [appwrite](https://appwrite.io) - 项目不限且不会暂停（支持 WebSocket），带认证服务。免费层每个项目含 1 个数据库、3 个存储桶、5 个函数。
  * [Clever Cloud](https://clever.cloud) - 欧洲 PaaS，提供自动化部署、自动扩缩容、托管数据库和基于 Git 的工作流。注册送 20 欧元免费额度，受限的 DEV 计划含免费 MySQL 和 PostgreSQL 数据库，以及 Heptapod、FS Buckets 等服务的免费额度。
  * [Choreo](https://wso2.com/choreo/) - AI 原生的内部开发者平台即服务。免费层含最多 5 个组件、每月 100 美元额度。
  * [codenameone.com](https://www.codenameone.com/) - 面向 Java/Kotlin 开发者的开源跨平台移动应用开发工具链。商业使用免费，项目数量不限
  * [Cohesivity](https://cohesivity.ai) - 专为 AI 代理打造的无头后端与服务，包含托管、数据库、存储、LLM 和第三方 API。支持代理自主注册。免费层含 10 个项目、10 万次边缘请求、10GB 对象存储、100 封邮件，以及每月 5 美元的 AI 与搜索额度。
  * [Daestro](https://daestro.com) - 跨云厂商和本地环境运行计算作业。免费层含最多 10 个并发作业、2 个计算实例、自托管计算、1 个云厂商、1 个容器镜像仓库和 1 个定时作业。
  * [Deplexo](https://deplexo.com/) - 面向开发者的 PaaS，用于部署和托管应用，支持基于 Git 的部署、自定义域名、自动 HTTPS 和 Dockerfile。可运行 Node.js、Python、Go、Java、Rust、PHP、静态站点等。免费层含 1 个应用（0.25 vCPU、128MB 内存、250MB 磁盘）和 100GB 带宽。
  * [domcloud.co](https://domcloud.co) - Linux 托管服务，提供与 GitHub 集成的 CI/CD、SSH 和 MariaDB/Postgres 数据库。免费版含 1GB 存储、每月 1GB 网络流量，仅限免费域名。
  * [encore.dev](https://encore.dev/) - 后端框架，通过静态分析提供自动基础设施、无样板代码等能力。为个人项目提供免费云托管。
  * [EthioDeploy](https://ethiodeploy.com/) - 托管与代理式编码平台，内置分析统计、数据库、GitHub CI/CD、免费子域名、CLI 和 AI 编码代理。免费层允许 1 个项目（256MB 内存/0.5 CPU），闲置 30 分钟后休眠，512MB 数据库，默认模型一次性 10 万 token。
  * [faable.com](https://faable.com/) - 部署应用，自动识别 Python 和 Node.js 框架。免费层每个项目含 1 个 0.5 CPU/1GB 内存实例、10GB 带宽、每天 10 次成功部署、自动 SSL 和内置 WAF，另有 OAuth 2.0/OIDC 认证。应用无流量 2 小时后休眠。服务器位于欧洲。
  * [gigalixir.com](https://gigalixir.com/) - Gigalixir 为 Elixir/Phoenix 应用提供 1 个永不休眠的免费实例，以及免费层 PostgreSQL 数据库（限 2 个连接、10,000 行、无备份）。
  * [Northflank](https://northflank.com) - 通过强大的 UI、API 和 CLI 构建部署微服务、作业和托管数据库。从版本控制和外部 Docker 镜像仓库无缝扩展容器。免费层含 2 个服务、2 个定时作业和 1 个数据库。
  * [Ownkube](https://ownkube.io) - 面向个人软件的云。用编码代理部署应用、worker、作业和托管数据库，预付额度 5 美元起且永不过期。免费层：Starter 计划在你自己的 AWS 账号里用 1 个实例运行一切，无需信用卡（实例费用直接付给 AWS）。
  * [pipedream.com](https://pipedream.com) - 为开发者打造的集成平台。基于任意触发器开发任意工作流。工作流就是代码，可[免费](https://docs.pipedream.com/pricing/)运行。无需管理服务器或云资源。
  * [pythonanywhere.com](https://www.pythonanywhere.com/) - Python 应用云托管。入门账号免费，1 个 Python Web 应用（your-username.pythonanywhere.com 域名）、512MB 私有文件存储、1 个 MySQL 数据库
  * [Ravion](https://www.ravion.com/) - 以 Git push 风格的工作流在你自己的 AWS 账号上部署 Web 服务、数据库等。Individuals 计划对单用户免费，含最多 50 个模块、每月 2,000 分钟流水线时长和 20 美元 AI token。AWS 费用通过 AWS 结算，可使用抵扣额度和 AWS 免费层。
  * [Runsite](https://runsite.app/) - 欧洲 PaaS，从 GitHub 自动部署 Web 服务或静态站点（免费 1 个 Web，0.1 vCPU/256MB）、托管 PostgreSQL 和 Valkey（Redis）（免费 30 天）、事务邮件（每月免费 3,000 封）、S3 兼容存储（免费 5GB），启动网站所需一应俱全。服务器位于德国。
  * [SnapDeploy](https://snapdeploy.dev/) - Docker 容器或 GitHub 仓库，托管在 AWS 上。免费层：最多 4 个容器、每月 100 运行小时、每天 10 次部署。闲置 15 分钟后休眠，下次请求时唤醒。无需信用卡。
  * [Staxa](https://staxa.dev/) - 多租户应用托管：通过 Web 应用或 API 集成，每个租户在隔离的 Kubernetes 命名空间中获得自己的应用、数据库、子域名和 TLS。免费层含 2 个租户，每租户最多 2 个服务（0.5 vCPU、512MB），免费应用闲置 24 小时后休眠。
  * [The Vibe Hosting](https://thevibehosting.com/) - 为编码代理提供零摩擦的 vibe 托管。一条 curl 命令，几秒内为你的代理提供一台带 HTTPS 子域名的 root Linux 主机。免费层：验证手机号后获得 2 核、512MB 服务器 7×24 运行，无需信用卡。
  * [Uppcoder](https://portal.uppcoder.com/) - 托管在自有基础设施上的全栈开发环境，可选框架和数据库引擎，HTTPS 加 SSH 访问，编辑器内置 VSCode 和终端。免费层：永久在线、2GB 磁盘和 2GB 内存。无需信用卡。
  * [velixir](https://velixir.net/) - 托管在欧盟的 PaaS，从源码构建任意语言的 Web 应用（Node.js、Python、Go、Ruby、PHP、Java、Elixir、Rust、.NET 等），无需 Dockerfile。免费层含 1 个应用（0.25 vCPU、256MB 内存，闲置时休眠）、带 TLS 的自定义域名，无需信用卡。
  * [WunderGraph](https://cloud.wundergraph.com) - 开源平台，让你快速构建、发布和管理现代 API。内置 CI/CD、GitHub 集成和自动 HTTPS。[免费计划](https://wundergraph.com/pricing)含最多 3 个项目、1GB 出站流量、每月 300 分钟构建时长
  * [YepCode](https://yepcode.io) - 在无服务器环境中连接 API 和服务的一体化平台。兼具无代码工具的敏捷与优势，又保留编程语言的全部能力。免费层含 [1,000 yeps](https://yepcode.io/pricing/)。

**[⬆️ 返回目录](#目录)**

## BaaS后端即服务

  * [Activepieces](https://www.activepieces.com) - 构建自动化流程，在应用后端连接多个应用。例如当应用触发事件时发送 Slack 消息或新增 Google Sheet 行。每月最多 5,000 个任务免费。
  * [back4app.com](https://www.back4app.com) - Back4App 是基于 Parse Platform 的易用、灵活、可扩展后端。
  * [backendless.com](https://backendless.com/) - 移动和 Web BaaS，免费 1GB 文件存储、每月 50,000 次推送通知、表中 1000 个数据对象。
  * [connectycube.com](https://connectycube.com) - 聊天消息不限、点对点语音视频通话、文件附件和推送通知。1000 用户以内的应用免费。
  * [convex.dev](https://convex.dev/) - 响应式后端即服务，托管你的数据（带关系的文档和可串行化 ACID 事务）、无服务器函数，以及向各类客户端推送更新的 WebSocket。小项目免费——最多 100 万条记录、每月 500 万次函数调用。
  * [FastHook](https://www.fasthook.io/) - 连接你的应用以自动化任务。免费计划含每月 5,000 积分，支持最多 3 个活跃工作流。
  * [Flutter Flow](https://flutterflow.io) - 不写一行代码构建 Flutter 应用 UI，还有 Firebase 集成。免费计划可完整使用 UI 构建器和免费模板。
  * [getstream.io](https://getstream.io/) - 几小时内而非几周，构建可扩展的应用内聊天、消息、音视频和信息流
  * [IFTTT](https://ifttt.ai/) - 自动化你喜爱的应用和设备。免费 2 个 Applet
  * [Integrately](https://integrately.com) - 一键自动化繁琐任务。免费 100 个任务、15 分钟间隔
  * [LeanCloud](https://leancloud.app/) - 移动后端。免费 1GB 数据存储、256MB 实例、每天 3000 次 API 请求和 1 万次推送。（API 与 Parse Platform 非常相似）
  * [nhost.io](https://nhost.io) - 面向 Web 和移动应用的无服务器后端。免费计划含 PostgreSQL、GraphQL（Hasura）、认证、存储和无服务器函数。
  * [onesignal.com](https://onesignal.com/) - 推送通知免费不限量。每月 10,000 封邮件发送，联系人不限，可使用自动预热（Auto Warm Up）。
  * [paraio.com](https://paraio.com) - 后端服务 API，带灵活认证、全文搜索和缓存。1 个应用免费，1GB 应用数据。
  * [pubnub.com](https://www.pubnub.com/) - 免费推送通知，每月最多 100 万条消息、100 台日活跃设备
  * [pusher.com](https://pusher.com/beams) - 2000 个月活跃用户以内推送通知免费不限量。单一 API 同时支持 iOS 和 Android 设备。
  * [simperium.com](https://simperium.com/) - 即时自动地把数据同步到各处，多平台，结构化数据发送和存储不限，每月最多 2,500 用户
  * [snill.ai](https://snill.ai) - AI 无代码平台，把自然语言描述变成完整业务系统，含关系型数据库、仪表盘、工作流、REST API 和 Webhook。面向个人经营者的免费计划含 2 个应用、1,000 条记录和每天 10 次 AI 请求。
  * [Supabase](https://supabase.com) - 开源的 Firebase 替代品，用于构建后端。免费计划提供认证、实时数据库和对象存储。
  * [tyk.io](https://tyk.io/) - API 管理，带认证、配额、监控和分析。提供免费云服务
  * [zapier.com](https://zapier.com/) - 连接你使用的应用以自动化任务。每 15 分钟 5 个 zap、每月 100 个任务，5 个活跃自动化、Webhook。

**[⬆️ 返回目录](#目录)**

## 低代码平台

  * [appsmith](https://www.appsmith.com/) - 低代码项目，用于构建管理面板、内部工具和仪表盘。可集成 15+ 种数据库和任意 API。
  * [BudiBase](https://budibase.com/) - Budibase 是开源低代码平台，几分钟内创建内部应用。支持 PostgreSQL、MySQL、MSSQL、MongoDB、REST API、Docker、K8s
  * [Clappia](https://www.clappia.com) - 为构建业务流程应用设计的低代码平台，可定制移动和 Web 应用。提供拖拽界面、离线支持、实时位置追踪，以及与各类第三方服务的集成
  * [lil'bots](https://www.lilbots.io/) - 在线编写和运行脚本，使用 OpenAI、Anthropic、Firecrawl 等免费内置 API。非常适合构建 AI 代理/内部工具并与团队分享。免费层含完整 API 访问、AI 编码助手和每月 10,000 执行积分。
  * [manubes](https://www.manubes.com) - 强大的无代码云平台，专注于工业生产管理。单用户免费，每月 100 万次工作流活动（[也有德语版](https://www.manubes.de)）。
  * [Mendix](https://www.mendix.com/) - 面向企业的快速应用开发，沙箱环境不限访问，每应用 0.5GB 存储和 1GB 内存。免费层也可使用 Studio 和 Studio Pro IDE。
  * [outsystems.com](https://www.outsystems.com/) - 企业级 Web 开发 PaaS，支持本地或云端，免费"个人环境"允许无限量代码和最多 1GB 数据库
  * [ReTool](https://retool.com/) - 构建内部应用的低代码平台。Retool 可高度定制：只要能用 JavaScript 和 API 写出来，就能在 Retool 里做出来。免费层每月最多 5 个用户，应用和 API 连接不限。
  * [ToolJet](https://www.tooljet.com/) - 可扩展的低代码框架，用于构建业务应用。连接数据库、云存储、GraphQL、API 端点、Airtable 等，用拖拽式应用构建器创建应用。
  * [UI Bakery](https://uibakery.io) - 低代码平台，更快构建自定义 Web 应用。支持拖拽构建 UI，并可通过 JavaScript、Python 和 SQL 高度定制。提供云端和自托管两种方案。5 个用户以内免费。

**[⬆️ 返回目录](#目录)**

## Web托管

  * [Alwaysdata](https://www.alwaysdata.com/) - 1GB 免费 Web 托管，支持 MySQL、PostgreSQL、RabbitMQ、.NET、Deno、Elixir、Go、Java、Lua、Node.js、PHP、Python、Ruby、Rust。自定义 Web 服务器，可通过 FTP、WebDAV 和 SSH 访问。含邮箱、邮件列表和应用安装器。免费计划不支持自定义域名。
  * [Awardspace.com](https://www.awardspace.com) - 免费 Web 托管 + 免费短域名，PHP、MySQL、应用安装器、邮件发送，无广告。
  * [BitHut](https://bithut.app) - 面向站点、机器人和脚本的智能托管，全团队共享一份记忆。通过 MCP 直接从 AI 助手部署，或从 GitHub、GitLab 部署，并以文档、决策日志和个人笔记的形式保留项目记忆。免费计划：1 个静态站点无时限、带 HTTPS 和 CDN 的自定义域名，无需信用卡。
  * [boomurl](https://boomurl.com) - 无需账号，把静态站点（HTML/Markdown/图片/PDF 或整个文件夹）发布到即时 HTTPS URL；免费层会显示小横幅。支持自定义域名。
  * [Bubble](https://bubble.io/) - 可视化编程，无代码构建 Web 和移动应用，免费（带 Bubble 品牌标识）。
  * [dAppling Network](https://www.dappling.network/) - 面向 Web3 前端的去中心化 Web 托管平台，专注于提升在线率和安全性，为用户提供额外访问入口。
  * [DigitalOcean](https://www.digitalocean.com/pricing) - 在 App Platform Starter 层免费构建部署 3 个静态站点。
  * [FreeFlarum](https://freeflarum.com/) - 社区驱动的免费 Flarum 托管，最多 250 用户（捐赠可去除页脚水印）。
  * [Harvis.dev](https://harvis.dev) - 通过 CLI（`npx harvis`）托管静态站点，无需配置文件或构建步骤。含免费子域名、免费表单提交收集、GitHub Actions 集成、CloudFlare CDN、免费 SSL。
  * [Koyeb](https://www.koyeb.com/) - 无服务器平台，免费 Hobby 计划提供每月 550 免费计算小时（免费层 512MB 内存）、1 个免费 PostgreSQL 数据库和自定义域名 SSL。
  * [MDB GO](https://mdbgo.com/) - 1 个项目免费托管，容器 TTL 两周，每项目 500MB 内存，SFTP - 1GB 磁盘空间。
  * [Mirin](https://mirin.com) - 面向小企业的网站平台与托管，带 AI 建站器和可视化编辑器。从免费首页改版开始；免费计划含 1 个托管站点（mymirin.com 地址）、最多 3 个页面、可视化编辑，每 30 天 10 个 AI 积分，带 Made with Mirin 标识（无需信用卡）。
  * [Neocities](https://neocities.org) - 静态托管，1GB 免费存储、200GB 带宽。
  * [Netlify](https://www.netlify.com/) - 免费构建、部署和托管静态站点/应用，每月 300 积分（相当于 30GB 带宽）。
  * [Pagehaus](https://pagehaus.app) - 纯 HTML 站点托管，通过 SFTP 或浏览器上传。免费计划：1 个站点、250MB 存储、每月 20GB 传输、pagehaus.site 子域名 HTTPS、联系表单、服务端包含（SSI）和无 Cookie 分析。无到期、无需信用卡。
  * [PandaStack](https://www.pandastack.io/) - 面向开发者的生态系统，包含多种形式的 Web 托管（静态托管、容器托管、WordPress 及众多几次点击即可启用的托管应用）。1 个免费 Web 托管（静态或容器）和 1 个免费数据库，100GB 带宽、每月 300 分钟构建时长。
  * [pantheon.io](https://pantheon.io/) - Drupal 和 WordPress 托管，自动化 DevOps 和可扩展基础设施。对开发者和代理商免费。无自定义域名。
  * [Qoddi](https://qoddi.com) - 类似 Heroku 的 PaaS 服务，以开发者为中心，功能全包。静态资源、预发布和开发应用有免费层。
  * [readthedocs.com](https://readthedocs.com/) - 免费文档托管，带版本管理、PDF 生成等
  * [Reliant](https://reliantlabs.io) - 按生产最佳实践托管、监控和部署你的服务。追踪、持续性能剖析、指标和日志全部内置，并与每次发布关联，可定位问题并按需自动回滚。每组织 1 个免费静态站点、1GiB 存储、每月 10GiB 流量、带 HTTPS 的 CDN、自定义域名，无需信用卡，用开源 forge CLI 部署。
  * [render.com](https://render.com) - 统一云平台，构建运行应用和站点，带免费 SSL、全球 CDN、私有网络、Git 自动部署，Web 服务、数据库和静态网页均有完全免费的计划。
  * [Revdoku](https://revdoku.com/) - 直接从 ChatGPT、Claude、Codex 等 AI 代理发布文件、报告、定制微站，成为公开或密码保护的网站。免费层：2GB 存储、2 个在线站点/应用、1 个数据库（25MB）、3 个 AI 连接、每桶 1000 个文件（单文件 100MB）、基础分析。
  * [ShipStatic](https://shipstatic.com) - AI 代理可自主操作的静态托管：`npx @shipstatic/ship ./dist` 即刻上线，无需安装、注册、仓库或构建。也提供 MCP、SDK 和 API。免费账号站点永久保留，自动 HTTPS、全球边缘分发、不计量带宽；自定义域名付费。
  * [Solta](https://solta.now) - Solta 把一个文件变成带独立链接的站点。粘贴 HTML、拖入文件夹或 PDF 即可分享。MCP 连接器让 Claude、ChatGPT 及任何支持 MCP 的 AI 应用替你发布和更新站点。免费计划含 2 个在线站点、100MB 存储、单次上传最大 10MB。无需账号即可发布。
  * [SourceForge](https://sourceforge.net/) - 免费发现、创建和发布开源软件
  * [surge.sh](https://surge.sh/) - 面向前端开发者的静态网页发布。站点不限，支持自定义域名
  * [tilda.cc](https://tilda.cc/) - 1 个站点、50 个页面、50MB 存储，仅可用 170+ 预定义模块中的主要部分，无字体、无 favicon、无自定义域名
  * [Vercel](https://vercel.com/) - 构建、部署和托管 Web 应用，免费 SSL、全球 CDN，每次 `git push` 都有独立预览 URL。非常适合 Next.js 及其他静态站点生成器。
  * [Versoly](https://versoly.com/) - 面向 SaaS 的建站工具——网站不限、70+ 模块、5 套模板、自定义 CSS、favicon、SEO 和表单。无自定义域名。
  * [Stormkit](https://www.stormkit.io) - 可自托管的 Vercel 替代品，用于构建、托管和部署现代前端与 JavaScript 应用。免费计划含 1 个应用、50GB 带宽、自定义域名不限和免费 SSL。

**[⬆️ 返回目录](#目录)**

## DNS

  * [1.1.1.1](https://developers.cloudflare.com/1.1.1.1/) - Cloudflare 提供的免费公共 DNS 解析器，快速安全（加密 DNS 查询）。可用于绕过运营商 DNS 封锁、防止 DNS 查询被窥探，以及[拦截成人和恶意内容](https://developers.cloudflare.com/1.1.1.1/1.1.1.1-for-families)。也可[通过 API](https://developers.cloudflare.com/1.1.1.1/encrypted-dns/dns-over-https/make-api-requests) 使用。注意：只是 DNS 解析器，不是 DNS 托管。
  * [1984.is](https://www.1984.is/product/freedns/) - 免费 DNS 服务，带 API 和众多其他免费 DNS 功能。
  * [cloudns.net](https://www.cloudns.net/) - 免费 DNS 托管，最多 1 个域名、50 条记录
  * [deSEC](https://desec.io) - 免费 DNS 托管，支持 API，以安全为设计初衷。运行在开源软件上，由 [SSE](https://www.securesystems.de/) 支持。
  * [dns.he.net](https://dns.he.net/) - 免费 DNS 托管服务，支持动态 DNS
  * [dnspod.com](https://www.dnspod.com/) - 免费 DNS 托管。
  * [DNSvivo](https://dnsvivo.com/) - 免费托管 DNS，带自动故障转移、加权负载均衡和动态 DNS（DDNS）。含 2 个域名、从 5 个地点监控的 5 个 IP 地址、3 条 DDNS 记录。
  * [duckdns.org](https://www.duckdns.org/) - 免费 DDNS，免费层最多 5 个域名。附各种环境的配置指南。
  * [Dynv6.com](https://dynv6.com/) - 免费 DDNS 服务，[支持 API](https://dynv6.com/docs/apis)，可管理多种 DNS 记录类型（如 CNAME、MX、SPF、SRV、TXT 等）。
  * [freedns.afraid.org](https://freedns.afraid.org/) - 免费 DNS 托管。还基于众多公共用户[贡献的域名](https://freedns.afraid.org/domain/registry/)提供免费子域名。注册后从 "Subdomains" 菜单获取免费子域名。
  * [Glauca](https://docs.glauca.digital/hexdns/) - 免费 DNS 托管，最多 3 个域名，支持 DNSSEC
  * [Hetzner](https://www.hetzner.com/dns-console) - Hetzner 提供的免费 DNS 托管，支持 API。
  * [huaweicloud.com](https://www.huaweicloud.com/intl/en-us/product/dns.html) - 华为提供的免费 DNS 托管
  * [luadns.com](https://www.luadns.com/) - 免费 DNS 托管，3 个域名，全功能（合理限额）
  * [namecheap.com](https://www.namecheap.com/domains/freedns/) - 免费 DNS，域名数量不限
  * [nextdns.io](https://nextdns.io) - 基于 DNS 的防火墙，每月 30 万次免费查询
  * [noip.at](https://noip.at/) - 免费 DDNS 服务，无注册、无跟踪、无日志、无广告。域名不限。
  * [noip](https://www.noip.com/) - 动态 DNS 服务，免费最多 3 个主机名，每 30 天需确认一次
  * [Nomadns](https://nomadns.net) - 免费开源 DDNS 服务。每账号 3 个子域名，每子域名最多 10 个设备主机名，IPv4/IPv6、HTTPS 更新、DNSSEC 和 ACME DNS-01。
  * [nip.io](https://nip.io/) - 免费 DNS 服务，查询内嵌 IP 地址的主机名时直接返回该 IP。
  * [zilore.com](https://zilore.com/en/dns) - 5 个域名免费 DNS 托管。
  * [zoneedit.com](https://www.zoneedit.com/free-dns/) - 免费 DNS 托管，支持动态 DNS。
  * [Zonomi](https://zonomi.com/) - 免费 DNS 托管服务，DNS 即时生效。免费计划：1 个 DNS 区域（域名），最多 10 条 DNS 记录。

**[⬆️ 返回目录](#目录)**

## 域名

  * [DigitalPlat](https://domain.digitalplat.org) - 免费子域名。
  * [DNSHE](https://www.dnshe.com/) - 多种域名后缀的免费子域名注册，支持自定义域名服务器。
  * [isroot.in](https://isroot.in) - 免费 isroot.in 子域名。
  * [pp.ua](https://nic.ua/) - 免费 pp.ua 子域名。

**[⬆️ 返回目录](#目录)**

## IaaS基础设施即服务

  * [4EVERLAND](https://www.4everland.org/) - 兼容 AWS S3——API、界面操作、CLI 等多种上传方式，安全、便捷、高效地从 IPFS 和 Arweave 网络上传存储文件。注册用户可免费获得 6GB IPFS 存储和 300MB Arweave 存储。小于 150KB 的 Arweave 文件上传免费。
  * [backblaze.com](https://www.backblaze.com/b2/) - Backblaze B2 云存储。10GB 免费（类 Amazon S3）对象存储，无时限
  * [filebase.com](https://filebase.com/) - 由区块链驱动的 S3 兼容对象存储。5GB 免费存储，无时限。
  * [InstaBox](https://instabox.sh/) - 面向 AI 代理和开发者的云端 Linux 机器，运行在 Firecracker 微虚拟机上，预装 Docker 和常用工具链。免费计划：1 台 4 vCPU/8GiB 机器、20GiB 磁盘、每月 5 个快照和 100GiB 出站流量，无需信用卡。非持久 VPS：免费机器闲置 30 分钟后暂停，单次会话最长运行 8 小时。
  * [Modal](https://modal.com) - AI 驱动的 IaaS；每月送 30 美元免费额度；持久存储的首个 TB-月永不消耗额度
  * [Out Plane](https://outplane.com) - 面向编码代理的云沙箱（Hangars），另有位于德国的应用托管。免费：Hangars——供 Claude Code、Codex、Cursor 等代理运行的云机器，无需信用卡；代理使用你自己的套餐或 API 密钥。应用托管付费，9 美元/月起，14 天免费试用。

**[⬆️ 返回目录](#目录)**

## 托管数据服务

  * [8base.com](https://www.8base.com/) - 8base 是为 JavaScript 开发者打造的全栈低代码开发平台，基于 MySQL、GraphQL 和无服务器后端即服务。用 UI 应用构建器快速开始构建 Web 应用并快速扩展。免费层含：2,500 行、500 存储、无服务器计算 1Gb/h、客户端应用用户 5 个。
  * [airtable.com](https://airtable.com/) - 看起来像电子表格，实际是关系型数据库。base 不限，每 base 1,200 行，每月 1,000 次 API 请求
  * [Aiven](https://aiven.io/) - Aiven 在其开源数据平台上提供免费 PostgreSQL 和 Valkey（Redis 兼容）计划。单节点、1 CPU、1GB 内存、1GB 存储。可轻松迁移到更大计划或跨云。
  * [BackupDrill](https://backupdrill.com) - 把 Supabase 项目备份到你自己的 S3/R2/B2 存储桶，并定期执行恢复演练以验证备份可恢复。免费计划：1 个项目每周备份，首次备份可做 1 次恢复演练。
  * [CockroachDB Cloud](https://www.cockroachlabs.com/pricing/) - 免费层每月提供 5000 万 RU 和 10GiB 存储（相当于 15 美元价值）。（[什么是 Request Units](https://docs.cockroachlabs.com/docs/cockroachcloud/metrics-request-units)）
  * [codehooks.io](https://codehooks.io/) - 易用的 JavaScript 无服务器 API/后端和 NoSQL 数据库服务，带函数、类 MongoDB 查询、键值查找、作业系统、实时消息、worker 队列、强大的 CLI 和基于 Web 的数据管理器。免费计划 5GB 存储、每分钟 60 次 API 调用，含 2 名开发者。无需信用卡。
  * [Couchbase Capella](https://www.couchbase.com/products/capella/) - 部署永久免费层的全托管数据库集群，1 节点、8GB 存储，为开发者打造，覆盖从 IoT 到 AI 的下一代应用
  * [CrateDB](https://cratedb.com/) - 面向实时分析的分布式开源 SQL 数据库。[免费层 CRFREE](https://crate.io/lp-crfree)：单节点 2 CPU、2GiB 内存、8GiB 存储。每组织 1 个集群，无需支付方式。
  * [filess.io](https://filess.io) - filess.io 平台可免费创建 2 个数据库，每个最大 10MB，支持 MySQL、MariaDB、MongoDB 和 PostgreSQL。
  * [InfluxDB](https://www.influxdata.com/) - 时序数据库，免费额度：每 5 分钟 3MB 写入、每 5 分钟 30MB 读取、10,000 个序列基数
  * [Layerbase](https://layerbase.com/) - 2 个免费托管数据库，可选：Postgres、MariaDB、Redis、Valkey、DuckDB、SQLite、libSQL 和 TypeDB，全部带 TLS。8 种免费引擎中 7 种可分支，每数据库 1 个分支——免费层吞吐限额每天 10GB、每周 50GB、每月 150GB。更高层另有 10 种引擎且不计量。
  * [MemCachier](https://www.memcachier.com/) - 托管 Memcache 服务。25MB 以内免费，1 个代理服务器和基础分析
  * [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) - 免费层提供 512MB
  * [Neo4j Aura](https://neo4j.com/cloud/aura/) - 托管原生图数据库/分析平台，带 Cypher 查询语言和 REST API。图规模有限制（20 万节点、40 万关系）。
  * [Neon](https://neon.com) - 托管 Postgres，每项目 0.5GB 存储、100 个项目、每项目 10 个分支、每项目每月 100 CU-小时计算，自动扩缩容至 2 CU，5 分钟后缩容到零。含 S3 兼容对象存储，每项目 5GB，随数据库一起分支。每项目 5GB 网络传输，各产品共享。
  * [Nile](https://www.thenile.dev/) - 面向 B2B 应用的 Postgres 平台。数据库不限、永久在线不关机、共 1GB 存储、5000 万查询 token、自动扩缩容、向量嵌入不限
  * [Prisma Postgres](https://prisma.io/postgres) - 超快托管 Postgres（PostgreSQL 17），基于 unikernel 运行在裸金属上，零冷启动。免费计划含 1.01GB 存储、每月 20 万次操作和 50 个数据库，无需信用卡。兼容任何 Postgres 客户端或 ORM。
  * [Qdrant](https://qdrant.tech/) - 用于嵌入数据的向量数据库，单节点集群，0.5 vCPU、1GB 内存、4GB 磁盘。
  * [Raff](https://rafftechnologies.com/products/managed-databases) - 托管 PostgreSQL、MySQL 和 Valkey，每账号 1 个免费数据库且无到期，1 vCPU、1GB 内存、2GB 存储（Valkey：512MB 内存），PostgreSQL 支持 20 个直连和 200 个池化连接，所有数据库带 TLS，7 天无连接后暂停，约 1 分钟恢复。无出站流量费。
  * [restdb.io](https://restdb.io/) - 快速直接的 NoSQL 云数据库服务。提供模式、关系、自动 REST API（类 MongoDB 查询）和高效的多用户管理界面。免费计划允许 3 个用户、2500 条记录、每秒 1 次 API 请求。
  * [ReviveDB](https://revivedb.dev/) - 为你的 Supabase 应用留一条后路。ReviveDB 保留数据库及认证、存储文件、边缘函数和受支持项目配置的恢复点，只有从备份成功恢复并比对后才算备份就绪。免费计划覆盖 1 个项目，每周备份、3 个恢复点。
  * [SeaTable](https://seatable.com/) - Seafile 团队打造的灵活类电子表格数据库。表不限、2,000 行、1 个月版本历史、最多 25 名团队成员。
  * [skyvia.com](https://skyvia.com/) - 云数据平台提供免费层，测试期内所有计划完全免费
  * [StackBy](https://stackby.com/) - 一个工具兼具电子表格的灵活性、数据库的能力，并内置与常用商业应用的集成。免费计划含用户不限、10 个 stack、每 stack 2GB 附件。
  * [Tinybird](https://tinybird.co) - 无服务器托管 ClickHouse，通过 HTTP 无连接摄入数据，并可把 SQL 查询发布为托管 HTTP API。免费层无时限，10GB 存储 + 每天 1000 次 API 请求。
  * [Turso by ChiselStrike](https://turso.tech/) - Turso 把 SQLite 的开发体验带到边缘数据库。提供永久免费 Starter 计划：共 9GB 存储、最多 500 个数据库、最多 3 个位置、每月 10 亿行读取，支持基于 SQLite 的本地开发。
  * [Upstash](https://upstash.com/) - 无服务器 Redis，免费层每月最多 50 万次命令、数据库最大 256MB、20 个并发连接

**[⬆️ 返回目录](#目录)**

## 隧道WebRTC与WebSocket等服务

  * [cname.dev](https://cname.dev/) - 免费安全的动态反向代理服务。
  * [conveyor.cloud](https://conveyor.cloud/) - Visual Studio 扩展，把 IIS Express 暴露到局域网，或通过隧道暴露到公网 URL。
  * [Expose](https://expose.dev/) - 通过安全隧道暴露本地站点。免费计划含欧盟服务器、随机子域名、单用户。
  * [Hamachi](https://www.vpn.net/) - LogMeIn Hamachi 是托管 VPN 服务，把类局域网网络安全地扩展到分布式团队，免费计划网络数量不限，每网络最多 5 人
  * [Hookdeck](https://hookdeck.com/pricing) - 随时随地开发、测试和监控 Webhook。每月 10 万次请求和 10 万次尝试，保留 3 天。
  * [localhost.run](https://localhost.run/) - 通过隧道把本地运行的服务器暴露到公网 URL。
  * [localtonet](https://localtonet.com/) - 多协议隧道：HTTP、TLS、TCP、UDP、文件服务器（默认、SFTP、WebDAV）和代理隧道（HTTP、SOCKS5、Shadowsocks、VLESS）。免费计划：1 条隧道、每月 1GB 带宽、30 分钟超时（HTTP 隧道除外）。
  * [localtunnel](https://theboroer.github.io/localtunnel-www/) - 通过隧道把本地运行的服务器暴露到公网 URL。免费托管版，且[开源](https://github.com/localtunnel/localtunnel)。
  * [LocalXpose](https://localxpose.io) - 反向代理，把 localhost 服务器暴露到互联网。免费计划隧道存活 15 分钟。
  * [ngrok.com](https://ngrok.com/) - 通过隧道把本地运行的服务器暴露到公网 URL。
  * [Pinggy](https://pinggy.io) - 一条命令为 localhost 生成公网 URL，无需下载。HTTPS/TCP/TLS 隧道。免费计划隧道存活 60 分钟。
  * [Radmin VPN](https://www.radmin-vpn.com/) - 通过 VPN 把多台计算机连接成类局域网网络。节点不限。（Hamachi 替代品）
  * [serveo](https://serveo.net/) - 把本地服务器暴露到互联网。无需安装、无需注册。免费子域名，无限制。
  * [stun:global.stun.twilio.com:3478?transport=udp](stun:global.stun.twilio.com:3478?transport=udp) - Twilio STUN
  * [stun:stun.l.google.com:19302](stun:stun.l.google.com:19302) - Google STUN
  * [Tailscale](https://tailscale.com/) - 零配置 VPN，使用开源 WireGuard 协议。可安装在 MacOS、iOS、Windows、Linux 和 Android 设备上。个人用途免费，100 台设备、3 个用户。
  * [webhookrelay.com](https://webhookrelay.com) - 管理、调试、分发和代理所有 Webhook 到公网或内网（如 localhost）目的地。还可通过获取公网 HTTP 端点，把私有网络中运行的服务器通过隧道暴露（`https://yoursubdomain.webrelay.io <----> http://localhost:8080`）。
  * [Xirsys](https://www.xirsys.com/pricing/) - STUN 使用不限 + 每月 500MB TURN 带宽，带宽封顶，单一地理区域。
  * [ZeroTier](https://www.zerotier.com) - 自由开源的托管虚拟以太网即服务。免费计划端到端加密网络不限，每网络 25 个客户端。提供桌面/移动/NAS 客户端；Web 界面可配置自定义路由规则、审批私有网络的新客户端节点

**[⬆️ 返回目录](#目录)**

## 问题跟踪与项目管理

  * [acunote.com](https://www.acunote.com/) - 免费项目管理和 SCRUM 软件，最多 5 名团队成员
  * [AgileHero](https://agilehero.io/) - 一体化项目管理工具。免费计划含看板、待办列表、史诗、估算扑克、MCP 服务器、REST API 和 Webhook，2 个用户。
  * [Archboard](https://getarchboard.app/) - 团队和 AI 代理可实时协作编辑的架构图。免费计划：1 个席位、3 张图、全部内置节点包，以及与 AI 代理的实时编辑（MCP）。
  * [asana.com](https://asana.com/) - 带协作者的私有项目免费
  * [Backlog](https://backlog.com) - 团队交付优秀项目所需的一切尽在一个平台。免费计划提供 1 个项目、10 个用户、100MB 存储。
  * [Basecamp](https://basecamp.com/personal) - 待办清单、里程碑管理、论坛式消息、文件共享和时间追踪。最多 3 个项目、20 个用户、1GB 存储。
  * [bitrix24.com](https://www.bitrix24.com/) - 内网和项目管理工具。免费计划 5GB，用户不限。
  * [cacoo.com](https://cacoo.com/) - 在线实时图表：流程图、UML、网络图。免费每图最多 15 用户、25 张表
  * [clickup.com](https://clickup.com/) - 项目管理。免费，带云存储的高级版。提供移动应用和 Git 集成。
  * [Clockify](https://clockify.me) - 时间追踪和工时表应用，跨项目追踪工作时长。用户不限，永久免费。
  * [Cloudcraft](https://cloudcraft.co/) - 用 Cloudcraft 可视化设计器几分钟内绘制专业架构图，针对 AWS 优化，智能组件还能展示实时数据。免费计划单用户私有图不限。
  * [Confluence](https://www.atlassian.com/software/confluence) - Atlassian 的内容协作工具，帮助团队高效协作和共享知识。10 个用户以内免费。
  * [Crosswork](https://crosswork.app/) - 多功能项目管理平台。最多 3 个项目免费，用户不限，1GB 存储。
  * [diagrams.net](https://app.diagrams.net/) - 在线图表，本地存储于 Google Drive、OneDrive 或 Dropbox。全部功能和存储级别免费
  * [easyretro.io](https://www.easyretro.io/) - 简单直观的迭代回顾工具。免费计划 3 个公开看板，每看板每月 1 份问卷。
  * [freedcamp.com](https://freedcamp.com/) - 任务、讨论、里程碑、时间追踪、日历、文件和密码管理器。免费计划项目、用户和文件存储均不限。
  * [GForge](https://gforge.com) - 面向复杂项目的项目管理和问题跟踪工具集，提供本地部署和 SaaS 两种选择。SaaS 免费计划前 5 个用户免费，开源项目免费。
  * [gleek.io](https://www.gleek.io) - 面向开发者的免费描述转图表工具。用关键词创建非正式 UML 类图、对象图或实体关系图。
  * [GraphQL Inspector](https://github.com/marketplace/graphql-inspector) - GraphQL Inspector 输出两个 GraphQL 模式之间的变更列表，每处差异都精确解释并标记为破坏性、非破坏性或危险。
  * [Helploom](https://helploom.com) - 客户支持软件，永久免费计划提供在线聊天。简单、轻量、美观。安装只需复制粘贴一段脚本。由开发者打造。
  * [HeyRetro](https://heyretro.io/) - 实时迭代回顾平台，带投票、计时器、问卷、访客协作和破冰游戏。永久免费计划含每月 1 个看板、匿名问卷和访客链接分享。
  * [Hygger](https://hygger.io) - 项目管理平台。免费计划用户、项目和看板不限，100MB 存储。
  * [Ilograph](https://www.ilograph.com/) - 交互式图表，让用户从多视角、多细节层级查看基础设施。图表可用代码表达。免费层私有图不限，最多 3 名查看者。
  * [Jira](https://www.atlassian.com/software/jira) - 众多企业环境使用的高级软件研发项目管理工具。10 个用户以内免费。
  * [kan.bn](https://kan.bn/) - 强大灵活的看板应用，在一个地方组织工作、追踪进度、交付成果。免费计划最多 1 个用户，看板、列表、卡片均不限。
  * [kanbanflow.com](https://kanbanflow.com/) - 基于看板的项目管理。免费，另有选项更多的高级版
  * [kanbantool.com](https://kanbantool.com/) - 基于看板的项目管理。免费计划 2 个看板、2 个用户，无附件或文件。
  * [Kitemaker.co](https://kitemaker.co) - 在产品研发全流程中协作，跨 Slack、Discord、Figma 和 GitHub 追踪工作。用户不限、空间不限。免费计划最多 250 个工作项。
  * [Kiter.app](https://www.kiter.app/) - 让任何人组织求职、追踪面试、机会和人脉。强大的 Web 应用和 Chrome 扩展。完全免费。
  * [Kumu.io](https://kumu.io/) - 关系图谱，带动画、装饰、过滤、聚类、电子表格导入等。免费层公开项目不限，图规模不限。学生可免费使用私有项目。若不想把文件公开放在网上，可用沙箱模式（上传、编辑、下载、丢弃）。
  * [leiga.com](https://www.leiga.com/) - Leiga 是用 AI 自动管理项目的 SaaS 产品，帮团队保持专注、释放巨大潜能，确保项目按计划推进。10 个用户以内免费，20 个自定义字段、2GB 存储，AI 视频录制限 5 分钟/条，自动化每用户每月 20 次。
  * [Linear](https://linear.app/) - 界面精简的问题跟踪器。成员不限免费，单文件上传最大 10MB，250 个问题（不含归档）
  * [Lucidchart](https://www.lucidchart.com/) - 带协作功能的在线图表工具。免费计划 3 个可编辑文档、100 套专业模板和基础协作功能。
  * [MeisterTask](https://www.meistertask.com/) - 团队在线任务管理。最多 3 个项目免费，项目成员不限。
  * [myspec.dev](https://myspec.dev/) - 规格驱动开发（SDD）架构工具，通过访谈开发者生成结构化 4 文件规格包，带 MCP 服务器集成。免费层覆盖 20 个项目、100 个规格文件。
  * [nTask](https://www.ntaskmanager.com/) - 项目管理软件，让团队协作、规划、分析和管理日常任务。Essential 计划永久免费，100MB 存储、5 个用户/团队。工作区、会议、任务分配、工时表和问题跟踪不限。
  * [Plane](https://plane.so/) - Plane 是简单、可扩展的开源项目与产品管理工具。成员不限免费，单文件上传最大 5MB，1000 个问题。
  * [planitpoker.com](https://www.planitpoker.com/) - 免费在线计划扑克（估算工具）
  * [point.poker](https://www.point.poker/) - 在线计划扑克（基于共识的估算工具）。用户、团队、会话、轮次和投票均不限免费。无需注册。
  * [Pulse.red](https://pulse.red) - 免费的极简项目时间追踪和工时表应用。
  * [ScrumFast](https://www.scrumfast.com) - 界面非常直观的 Scrum 看板，5 个用户以内免费。
  * [Sflow](https://sflow.io) - sflow.io 是为敏捷软件开发、营销、销售和客户支持打造的项目管理工具，尤其适合外包和跨组织协作项目。免费计划最多 3 个项目、5 名成员。
  * [Shake](https://www.shakebugs.com/) - 移动应用的应用内 Bug 报告与反馈工具。免费计划每应用每月 10 条 Bug 报告。
  * [Shortcut](https://shortcut.com/) - 项目管理平台。10 个用户以内永久免费。
  * [Suggix](https://www.suggix.com/) - 反馈、路线图和更新日志工具；免费计划路线图和更新日志功能不限，另有 1 个反馈看板、100 条反馈、1 名管理员，终端用户不限。
  * [taiga.io](https://taiga.io/) - 面向初创公司和敏捷开发者的项目管理平台，开源项目免费
  * [taskade.com](https://www.taskade.com/) - 实时协作任务清单和团队大纲。免费计划 1 个工作区，任务和项目不限；1GB 文件存储；1 周项目历史；每场视频会议 5 名参会者。
  * [teamwork.com](https://teamwork.com/) - 项目管理与团队聊天。5 个用户、2 个项目免费。另有高级计划。
  * [teleretro.com](https://www.teleretro.com/) - 简单有趣的回顾工具，带破冰、GIF 和表情。免费计划含 3 场回顾，成员不限。
  * [Tenzu](https://tenzu.net/) - 面向敏捷团队的轻量项目管理工具。SaaS 依靠自愿捐助；用户永远可以选 0 元，功能无付费墙 {[详情](https://tenzu.net/pricing/)}
  * [titanapps.io](https://titanapps.io/) - 面向 Jira 和 monday.com 的生产力工具，在问题/任务内提供结构化检查清单、模板和审批。小团队有免费计划。
  * [todoist.com](https://todoist.com/) - 协作与个人任务管理。免费计划含：5 个活跃项目、每项目 5 个用户、最大 5MB 文件上传、3 个过滤器、1 周活动历史。
  * [Toggl](https://toggl.com/) - 提供两款免费生产力工具。[Toggl Track](https://toggl.com/track/) 是时间管理与追踪应用，免费计划为自由职业者设计，无缝计时和报告，追踪记录、项目、客户、标签、报告等均不限。[Toggl Plan](https://toggl.com/plan/) 用于任务规划，独立开发者免费，任务、里程碑和时间线不限。
  * [trello.com](https://trello.com/) - 基于看板的项目管理。个人看板不限，10 个团队看板。
  * [Tweek](https://tweek.so/) - 简单的每周待办日历与任务管理。
  * [UserJot](https://userjot.com) - 在线聊天、反馈看板、路线图和更新日志，让客户的声音直达构建产品的人和代理。免费计划：帖子不限、用户不限、3 个管理员角色、2 个反馈看板、路线图、更新日志。
  * [Wikifactory](https://wikifactory.com/) - 产品设计服务，带项目、版本控制和问题跟踪。免费计划项目和协作者不限，3GB 存储。
  * [Yodiz](https://www.yodiz.com/) - 敏捷开发和问题跟踪。3 个用户以内免费，项目不限。
  * [YouTrack](https://www.jetbrains.com/youtrack/buy/#edition=incloud) - 开源项目和私有项目可免费使用托管版 YouTrack（InCloud，3 个用户免费）。含时间追踪和敏捷看板
  * [zenhub.com](https://www.zenhub.com) - 唯一内置于 GitHub 的项目管理方案。公共仓库、开源和非营利组织免费
  * [zenkit.com](https://zenkit.com) - 项目管理与协作工具。5 名成员以内免费，5GB 附件。
  * [Zube](https://zube.io) - 项目管理，免费计划 4 个项目、4 个用户。支持 GitHub 集成。

**[⬆️ 返回目录](#目录)**

## 存储与媒体处理

  * [AndroidFileHost](https://androidfilehost.com/) - 免费文件分享平台，速度、带宽、文件数、下载数等均不限。主要面向 Android 开发相关文件，如 APK 构建、自定义 ROM 和修改等，但似乎也接受其他文件。
  * [anon.li Drop](https://anon.li/drop) - 零知识端到端加密文件分享，客户端 AES-256-GCM 加密，服务端零数据访问。通过网站、CLI 或 API 免费上传最大 5GB 文件，最长保留 3 天。
  * [borgbase.com](https://www.borgbase.com/) - 简单安全的 Borg Backup 异地备份托管。10GB 免费备份空间、2 个仓库。
  * [cloudinary.com](https://cloudinary.com/) - 面向网站和应用的图片上传、强大处理、存储和分发，提供 Ruby、Python、Java、PHP、Objective-C 等库。免费层含每月 25 积分。1 积分等于 1,000 次图片变换、1GB 存储或 1GB CDN 用量。
  * [degoo.com](https://degoo.com/) - 基于 AI 的云存储，免费最多 20GB、3 台设备、5GB 邀请奖励（账号 90 天不活跃则失效）。
  * [dlvr.sh](https://dlvr.sh/) - 面向代理和自动化的临时文件交付。免费层每 24 小时 10 次交付，支持 API、MCP 和 CLI。
  * [Dropshare](https://dropsha.re) - 零知识文件分享。AES-256-GCM 端到端加密、客户端处理、服务端零数据访问。免费上传最大 1GB 文件，不收集数据。
  * [embed.ly](https://embed.ly/) - 提供网页媒体嵌入、响应式图片缩放和网页元素提取的 API。每月最多 5,000 个 URL 免费，15 请求/秒
  * [Ente](https://ente.io/) - Ente 是端到端加密的照片、视频和 2FA 密钥云。也可自托管，另有慷慨的永久免费层 10GB。免费层用户数据仅保留单副本。
  * [file.cafe](https://file.cafe/) - 无需账号，单文件最大 20GB 免费上传；文件 7 天后删除，免费账号 30 天。提供开源 CLI，可从终端或 CI 上传。
  * [FileShot.io](https://fileshot.io) - 零知识加密文件分享。AES-256-GCM 浏览器端加密，确保文件上传前已在浏览器内加密。发送方和接收方都无需账号。可自托管（MIT 开源）。免费层上传不限，无文件大小限制。
  * [file.io](https://www.file.io) - 2GB 文件存储。文件被下载一次后自动删除。提供 REST API。速率限制每分钟 1 次请求。
  * [freetools.site](https://freetools.site/) - 免费在线工具。转换或编辑文档、图片、音频、视频等。
  * [getpantry.cloud](https://getpantry.cloud/) - 简单的 JSON 数据存储 API，非常适合个人项目、黑客松和移动应用！
  * [GoFile.io](https://gofile.io/) - 免费文件分享和存储平台，可通过 Web 界面和 API 使用。文件大小、带宽、下载数等均不限。但文件不活跃（超过 10 天无下载）会被删除。
  * [gumlet.com](https://www.gumlet.com/) - 图片和视频托管、处理及 CDN 流媒体。免费层慷慨：视频每月 250GB、图片每月 30GB。
  * [icedrive.net](https://www.icedrive.net/) - 简单的云存储服务。10GB 免费存储
  * [image-charts.com](https://www.image-charts.com/) - 图片图表生成不限（带水印）
  * [ImageEngine](https://imageengine.io/) - ImageEngine 是易用的全球图片 CDN。60 秒内完成设置。支持 AVIF 和 JPEGXL，提供 WordPress、Magento、React、Vue 插件等。在[这里](https://imageengine.io/developer-program/)领取免费开发者账号。
  * [imagekit.io](https://imagekit.io) - 图片 CDN，带自动优化、实时变换和存储，几分钟即可集成到现有架构。免费计划每月最多 20GB 带宽。
  * [ImgBB](https://imgbb.com/) - ImgBB 是不限量的图片托管服务。把图片拖到屏幕任意位置即可。单图限 32MB。上传后获得直链、BBCode 和 HTML 缩略图。登录可查看上传历史。
  * [Imgbot](https://github.com/marketplace/imgbot) - Imgbot 是友好的机器人，优化你的图片、节省时间。优化后文件更小且画质不减。开源项目免费。
  * [imgen](https://www.jitbit.com/imgen/) - 实时图片生成 API（背景加文字、Logo），用于 opengraph 图片，免费、无水印、带 CDN
  * [imgix](https://www.imgix.com/) - 图片缓存、管理和 CDN。免费计划含 1000 张原图、无限变换和 100GB 带宽
  * [imgduck.com](https://imgduck.com/) - 极简快速的图片托管服务，支持直链和 API。免费层 1GB 存储，每月请求不限
  * [internxt.com](https://internxt.com) - Internxt Drive 是基于绝对隐私和不妥协安全的零知识文件存储服务。注册即永久免费获得 10GB！
  * [kraken.io](https://kraken.io/) - 网站性能图片优化即服务，免费计划单文件最大 1MB
  * [LibreQR](https://libreqr.com) - 免费二维码生成器，注重隐私、无跟踪。免费使用，不收集数据。
  * [MConverter](https://mconverter.eu/) - 批量转换文件。支持多种格式，包括 [AVIF](https://mconverter.eu/convert/to/avif/) 和 JXL。从视频提取图像帧、压缩 PDF。每 24 小时免费 15 个文件，单个最大 100MB，每批 8 个处理。
  * [nitropack.io](https://nitropack.io/) - 全自动完整前端优化（缓存、图片和代码优化、CDN），让网站提速。每月 5,000 次浏览以内免费
  * [npoint.io](https://www.npoint.io/) - JSON 存储，支持协作编辑模式
  * [MantleDB](https://mantledb.sh) - 面向脚本和小应用的匿名 JSON 存储。无需注册；更新用 Master AID，公开读取用只读 RID。免费层含 1 个桶（限 1MB），72 小时不活跃则回收。
  * [We.Team](https://www.we.team/en) - 在一个地方加密、分享、复制和移动所有云存储文件。基础计划文件传输不限，单文件最大 250MB，允许 5 个加密文件
  * [packagecloud.io](https://packagecloud.io/) - YUM、APT、RubyGem 和 PyPI 的托管包仓库。可申请受限免费计划和开源计划
  * [pcloud.com](https://www.pcloud.com/) - 云存储服务。最多 10GB 免费存储
  * [Pinata IPFS](https://pinata.cloud) - Pinata 是在 IPFS 上上传和管理文件的最简单方式。友好的界面和 IPFS API 让 Pinata 成为平台、创作者和收藏者最易用的 IPFS 固定服务。1GB 免费存储，含 API 访问。
  * [plot.ly](https://plot.ly/) - 绘制并分享你的数据。免费层公开文件不限、10 个私有文件
  * [podio.com](https://podio.com/) - 最多 5 人团队可使用 Podio，体验基础计划功能（用户管理除外）
  * [Proton Drive](https://proton.me/drive) - 超安全云存储，存放文件和重要文档。免费计划 5GB 存储。
  * [QRdx](https://qrdx.dev) - 免费开源二维码生成器，另有无需密钥的图片 API（SVG、PNG、WebP 或 EPS）。免费：无需账号静态二维码不限，图片 API 每分钟最多 300 次请求，免费账号 10 个带扫描分析的动态二维码。
  * [QRtracer](https://qrtracer.io) - 免费二维码生成器，内置扫描分析、批量生成和品牌定制，专注可靠、无任何广告。
  * [QuickChart](https://quickchart.io) - 生成可嵌入的图片图表、图形和二维码
  * [redbooth.com](https://redbooth.com) - P2P 文件同步，2 个用户以内免费
  * [resmush.it](https://resmush.it) - reSmush.it 是提供图片优化的免费 API，已集成到 WordPress、Drupal、Magento 等最常见 CMS。它是使用最广的图片优化 API，已处理超 70 亿张图片，仍然免费。
  * [Rixl](https://rixl.com) - 视频、图片和信息流媒体基础设施 API，带自适应 HLS 转码、自动优化、分析和多语言 SDK。免费层（0 美元/月）含 50GB 视频存储、1GB 图片存储、最多 3 名团队成员、每小时 100 次 API 调用。
  * [sirv.com](https://sirv.com/) - 智能图片 CDN，实时优化和缩放。免费层含 500MB 存储和 2GB 带宽。
  * [SlingSite](https://slingsite.github.io) - 免费批量生成图片和视频的全部优化版本。每张图片获得 AVIF、WEBP 和 JPG 三种格式×三种选定分辨率（桌面、平板、移动）；视频获得 WebM（VP9）、MP4（HEVC 即 H.265）和 MP4（AVC 即 H.264），外加首帧封面图。
  * [sync.com](https://www.sync.com/) - 端到端加密云存储服务。5GB 免费存储
  * [Tigris](https://www.tigrisdata.com/) - S3 兼容对象存储，无出站流量费。免费层含 5GB 存储、每月 10,000 次写请求和 100,000 次读请求，无需信用卡。
  * [tinypng.com](https://tinypng.com/) - 压缩和缩放 PNG/JPEG 图片的 API，每月免费 500 次压缩
  * [transloadit.com](https://transloadit.com/) - 处理文件上传及视频、音频、图片、文档编码。开源、慈善机构和学生（通过 GitHub 学生开发者包）免费。商业应用可免费试用 2GB
  * [twicpics.com](https://www.twicpics.com) - 响应式图片即服务。提供图片 CDN、媒体处理 API 和自动化图片优化的前端库。每月 3GB 流量以内免费。
  * [uploadcare.com](https://uploadcare.com/hub/developers/) - Uploadcare 提供基于前沿算法的媒体管道终极工具包。所有功能对开发者完全免费：文件上传 API 和 UI、图片 CDN 与源站服务、自适应分发、智能压缩。免费层 3000 次上传、3GB 流量、3GB 存储。
  * [VaocherApp QR Code Generator](https://www.vaocherapp.com/qr-code-generator) - 轻松为礼品卡、礼券和促销创建定制二维码。支持自定义样式、颜色、Logo……

**[⬆️ 返回目录](#目录)**

## 设计与UI

  * [app.page](https://app.page) - 面向应用商店要求的落地页、支持页和隐私页的建站工具。1 个应用免费，含全部主题、多语言支持、带小 app.page 徽标的免费子域名和托管。另有无需账号的免费截图生成器。
  * [Beste](https://beste.co) - 基于 shadcn/ui 模块、组合优先的建站工具。免费计划可绑定自己的自定义域名，含页面不限、多语言支持、博客、表单和托管。
  * [BoxySVG](https://boxy-svg.com) - 免费可安装的 Web 应用，绘制 SVG 并导出为 SVG、PNG、jpeg 等格式。
  * [BrandIcons](https://brandicons.dev) - Favicon API。基于 AI 发现，即使域名没有图标甚至没有 Web 服务器也能找到。免费层每月 50 万次请求（需署名）。
  * [Calendar Icons Generator](https://calendariconsgenerator.app/) - 一键生成全年独特图标，完全免费
  * [Canva](https://canva.com) - 免费在线设计工具，创作视觉内容。
  * [CodedThemes](https://codedthemes.com/) - 提供精心制作的管理仪表盘和 UI 套件，简化并加速现代 Web 开发。
  * [Excalidraw](https://excalidraw.com/) - 免费在线绘图文档网页，支持免费保存到本地和导出。
  * [figma.com](https://www.figma.com) - 面向团队的在线协作设计工具；免费层文件和查看者不限，最多 2 名编辑者、3 个项目。
  * [Flows](https://flows.sh/) - 完全可定制的产品采用平台，构建引导和用户参与体验。每月追踪用户 250 人以内免费。
  * [JoyDemo](https://joydemo.com) - 为网站或应用创建可交互、可点击的演示。免费，演示和观看次数均不限。
  * [lensdump.com](https://lensdump.com/) - 免费云图片托管。
  * [Logo.dev](https://www.logo.dev) - 公司 Logo API，覆盖 4400 万+ 品牌，像调用 URL 一样简单。前 10,000 次 API 调用免费。
  * [logoapi.sh](https://logoapi.sh/) - 公司 Logo API，无需密钥或注册，是 Clearbit Logo API 的理想替代，为任意域名提供 SVG Logo。每站点每月 200 万次免费请求。
  * [marvelapp.com](https://marvelapp.com/) - 设计、原型和协作，免费计划限 1 个用户、1 个项目。
  * [Mindmup.com](https://www.mindmup.com/) - 免费思维导图不限，存储在云端。任何设备随时随地即时访问你的思维导图。
  * [Mockplus iDoc](https://www.mockplus.com/idoc) - Mockplus iDoc 是强大的设计协作与交付工具。免费计划含 3 个用户、5 个项目，全功能可用。
  * [photopea.com](https://www.photopea.com) - 免费高级在线设计编辑器，Adobe Photoshop 风格界面，支持 PSD、XCF 和 Sketch 格式（Adobe Photoshop、Gimp 和 Sketch App）。
  * [Plasmic](https://www.plasmic.app/) - 快速、易用、健壮的 Web 设计工具和页面构建器，可集成到你的代码库。构建响应式页面或复杂组件；可选用代码扩展；发布到生产站点和应用。
  * [Proto.io](https://www.proto.io) - 无需编码创建完全可交互的 UI 原型。免费试用结束后自动进入免费层。免费层含 1 个用户、1 个项目、5 个原型、100MB 在线存储和 proto.io 应用预览。
  * [Quant Ux](https://quant-ux.com/) - Quant Ux 是原型与设计工具——完全免费且开源。
  * [Shadcn Studio](https://shadcnstudio.com/theme-editor) - 在不同组件和布局中预览主题修改效果。
  * [Canva](https://www.canva.com/mockups/) - 创建产品样机，200 个免费样机。
  * [SVGicons.com](https://svgicons.com/) - 免费搜索引擎，覆盖 31.2 万+ 开源 SVG 图标，提供可直接使用的 SVG、React、Vue、HTML 和 CSS 代码。
  * [TeleportHQ](https://teleporthq.io/) - 低代码前端设计与开发平台。TeleportHQ 是协作式前端平台，即时创建发布无头静态网站。3 个免费项目、协作者不限、免费代码导出。
  * [Umso](https://www.umso.com/) - 为初创公司生成、编辑和发布精美网站与落地页，全程无代码。免费计划含 1 个站点（首页、博客、免费子域名），带 Umso 品牌标识。
  * [Unicorn Platform](https://unicornplatform.com/) - 轻松上手的落地页构建器，带托管。1 个网站免费。
  * [Updrafts.app](https://updrafts.app) - 基于 tailwindcss 设计的所见即所得建站工具。非商业用途免费。
  * [Webflow](https://webflow.com) - 所见即所得建站工具，带动画和网站托管。2 个项目免费。
  * [Webstudio](https://webstudio.is/) - Webflow 的开源替代品。免费计划在其域名下网站不限；5 个自定义域名网站；每月 1 万次浏览；2GB 资源存储。
  * [whimsical.com](https://whimsical.com/) - 协作流程图、线框图、便利贴和思维导图。最多创建 4 个免费看板。
  * [Zeplin](https://zeplin.io/) - 设计师与开发者协作平台。展示设计、资源和风格指南。1 个项目免费。
  * [WrapPixel](https://www.wrappixel.com/) - 下载用 Angular、React、VueJs、NextJS 和 NuxtJS 制作的高质量免费及付费管理仪表盘模板！HTML 主题和 UI 套件，更快创建应用！
  * [Themeselection](https://themeselection.com/) - 精选高质量、现代设计、专业易用的免费管理仪表盘模板。
  * [AdminMart](https://adminmart.com/) - 用 Angular、Bootstrap、React、VueJs、NextJS 和 NuxtJS 制作的高质量免费及付费管理仪表盘与网站模板！

**[⬆️ 返回目录](#目录)**

## 地图数据可视化

  * [Clockwork Micro](https://clockworkmicro.com/) - 如钟表般精准运转的地图工具。每月 5 万次免费查询（地图瓦片、db2vector、高程）。
  * [Foursquare](https://developer.foursquare.com/) - 通过 Places API 和 Pilgrim SDK 提供位置发现、场所搜索和情境感知内容。
  * [geoapify.com](https://www.geoapify.com/) - 矢量和栅格地图瓦片、地理编码、地点、路径规划、等时线 API。每天 3000 次免费请求。
  * [geocod.io](https://www.geocod.io/) - 通过 API 或 CSV 上传进行地理编码。每天 2500 次免费查询。
  * [geocodify.com](https://geocodify.com/) - 通过 API 或 CSV 上传进行地理编码和地理解析。每月 1 万次免费查询。
  * [geojs.io](https://www.geojs.io/) - 高可用 REST/JSON/JSONP IP 地理定位查询 API。
  * [Geokeo api](https://geokeo.com) - 地理编码 API，带语言纠错等功能。全球覆盖。每天 2,500 次免费查询
  * [graphhopper.com](https://www.graphhopper.com/) - 为路径规划、路线优化、距离矩阵、地理编码和地图匹配提供免费开发者包。
  * [here](https://developer.here.com/) - 面向地图和位置感知应用的 API 与 SDK。每月 25 万次事务免费。
  * [IPGeolocation.io](https://ipgeolocation.io/) - 免费 Developer 计划每天 1,000 个 API 积分，允许生产和商业用途。
  * [ipstack](https://ipstack.com/) - 通过 IP 地址定位和识别网站访客
  * [LatLng](https://www.latlng.work) - 地理编码、逆地理编码、地点、静态地图和矢量地图瓦片 API。免费层每天 3,000 次地理编码、300 次逆地理编码、100 张静态地图。
  * [locationiq.com](https://locationiq.com/) - 地理编码、地图和路径规划 API。每天 5000 次免费请求。
  * [mapbox.com](https://www.mapbox.com/) - 地图、地理空间服务和展示地图数据的 SDK。
  * [mapmira.com](https://mapmira.com/) - 地图瓦片、地理编码、路径规划和地图匹配 API。每月免费：25,000 次地图加载、100,000 个原始瓦片、30,000 个搜索单元、20,000 个路径单元、10,000 个匹配单元。
  * [mapricot.com](https://mapricot.com/) - 免费地图瓦片，另有地理编码、地点、路径规划和 IP 查询 API。每 30 天 25 万次免费请求。
  * [maps.stamen.com](https://maps.stamen.com/) - 免费地图瓦片和瓦片托管。
  * [maptiler.com](https://www.maptiler.com/cloud/) - 矢量地图、地图服务和地图可视化 SDK。免费矢量瓦片每周更新，4 种地图样式。
  * [nominatim.org](https://nominatim.org/) - OpenStreetMap 的免费地理编码服务，提供全球地址搜索和逆地理编码能力。
  * [opencagedata.com](https://opencagedata.com) - 聚合 OpenStreetMap 及其他开放地理源的地理编码 API。每天 2500 次免费查询。
  * [opengeocoding.com](https://opengeocoding.com) - Rust 编写、源码可见的地理编码器：基于开放数据的地址搜索、自动补全和逆地理编码。可自托管或使用托管 API。每月 5 万次免费查询。
  * [osmnames](https://osmnames.org/) - 地理编码，搜索结果按相关 Wikipedia 页面的热度排序。
  * [positionstack](https://positionstack.com/) - 全球地点和坐标的免费地理编码。个人用途每月 25,000 次请求。
  * [stadiamaps.com](https://stadiamaps.com/) - 地图瓦片、路径规划、导航及其他地理空间 API。非商业用途和测试每月 20 万免费积分。
  * [SqlInt](https://sqlint.com) - 浏览器内 SQL 工作区，免费工具含 JOIN 可视化、SQL 格式化、CSV/JSON 转 SQL 转换器和练习题，无需账号或信用卡。
  * [WayMatrix](https://www.waymatrix.io) - 提供北美地区的行程时长与距离矩阵、路线导航和等时线 API。免费计划每月 25,000 个元素，无需信用卡。
  * [waymorphic.com](https://waymorphic.com/) - 矢量地图瓦片（OpenMapTiles 模式）、MapLibre 样式、地理编码和逆地理编码 API。无 API 密钥、无请求限制，遵守合理使用政策。

**[⬆️ 返回目录](#目录)**

## 包构建系统

  * [build.opensuse.org](https://build.opensuse.org/) - 面向多个发行版（SUSE、EL、Fedora、Debian 等）的包构建服务。
  * [copr.fedorainfracloud.org](https://copr.fedorainfracloud.org) - 面向 Fedora 和 EL 的基于 Mock 的 RPM 构建服务。
  * [help.launchpad.net](https://help.launchpad.net/Packaging) - Ubuntu 和 Debian 构建服务。

**[⬆️ 返回目录](#目录)**

## IDE与代码编辑

  * [Android Studio](https://developer.android.com/studio) - Android Studio 为各类 Android 设备提供最快的应用构建工具。开源 IDE 对所有人免费，是最佳 Android 应用开发工具。支持 Windows、Mac、Linux，甚至 ChromeOS！
  * [Apache Netbeans](https://netbeans.apache.org/) - 开发环境、工具平台和应用框架。
  * [apiary.io](https://apiary.io/) - 协作式 API 设计，即时 API Mock 和自动生成文档（API 蓝图和用户不限免费，1 个管理员账号和托管文档）。
  * [BBEdit](https://www.barebones.com/) - BBEdit 是 macOS 上流行且可扩展的编辑器。免费模式提供[强大核心功能集](https://www.barebones.com/products/bbedit/comparison.html)，并可升级到高级功能。
  * [Binder](https://mybinder.org/) - 把 Git 仓库变成一组可交互的 Notebook。免费公共服务。
  * [BlueJ](https://bluej.org) - 为初学者设计的免费 Java 开发环境，全球数百万人使用。由 Oracle 支持，简洁 GUI 帮助初学者。
  * [Brackets](https://brackets.io/) - Brackets 是专为 Web 开发设计的开源文本编辑器。轻量、易用、高度可定制。
  * [cacher.io](https://www.cacher.io) - 代码片段管理器，带标签，支持 100+ 种编程语言。
  * [cocalc.ai](https://cocalc.ai/) - 云端协作计算。浏览器访问完整 Ubuntu，内置协作和大量免费数学、科学、数据科学软件，预装 Python、LaTeX、Jupyter Notebook、SageMath、scikitlearn 等。
  * [Code::Blocks](https://codeblocks.org) - 免费 Fortran 和 C/C++ IDE。开源，可在 Windows、macOS 和 Linux 上运行。
  * [Codeground](https://codeground.ai/) - 免费浏览器 IDE 和试验场，支持 15+ 种语言及 Postgres、MySQL、MongoDB、Redis。可分享片段、编码面试和云工作区。免费试验场无需安装。
  * [codiga.io](https://codiga.io/) - 编码助手，直接在 IDE 中搜索、定义和复用代码片段。个人和小组织免费。
  * [Components.studio](https://webcomponents.dev/) - 隔离编写组件、在 story 中可视化、测试并发布到 npm。
  * [Eclipse Che](https://www.eclipse.dev/che/) - 面向开发团队的基于 Web、Kubernetes 原生 IDE，多语言支持。开源、社区驱动。Red Hat 托管的在线实例见 [workspaces.openshift.com](https://workspaces.openshift.com/)。
  * [ForgeCode](https://forgecode.dev/) - AI 结对编程助手，支持 Claude、GPT4 系列、Grok、Deepseek、Gemini 及所有前沿模型。原生适配 CLI，与任何 IDE 无缝集成。免费层含基础 AI 模型访问（本地处理）。
  * [GetVM](https://getvm.io) - 即开即用的免费 Linux 和 IDE Chrome 侧边栏。免费层每天 5 台虚拟机。
  * [JDoodle](https://www.jdoodle.com) - 支持 60+ 种编程语言的在线编译器和编辑器，免费计划 REST API 代码编译每天最多 200 积分。
  * [jetbrains.com](https://jetbrains.com/products.html) - 生产力工具、IDE 和部署工具（即 [IntelliJ IDEA](https://www.jetbrains.com/idea/)、[PyCharm](https://www.jetbrains.com/pycharm/) 等）。学生、教师、开源项目和用户组免费许可。
  * [JSONPlaceholder](https://jsonplaceholder.typicode.com/) - 一些返回 JSON 格式假数据的 REST API 端点。源码也开放，可在本地运行服务器。
  * [Lazarus](https://www.lazarus-ide.org/) - Lazarus 是兼容 Delphi 的跨平台快速应用开发 IDE。
  * [LiveCodes](https://livecodes.io) - 开源客户端代码试验场，支持 90+ 种语言/框架。项目可保存、导出、分享、同步、部署（到 GitHub Pages）和嵌入网页。移动端友好。可自托管。免费不限量，无需账号。
  * [MarsCode](https://www.marscode.com/) - 免费的 AI 驱动云端 IDE。
  * [micro-jaymock](https://micro-jaymock.now.sh/) - 生成假 JSON 数据的微型 API Mock 微服务。
  * [mockaroo](https://mockaroo.com/) - Mockaroo 可生成 CSV、JSON、SQL 和 Excel 格式的逼真测试数据，也可为后端 API 创建 Mock。
  * [Mocklets](https://mocklets.com) - 基于 HTTP 的 Mock API 模拟器，帮助模拟 API 以实现更快的并行开发和更全面的测试，提供终身免费层。
  * [OneCompiler](https://onecompiler.com/) - 免费在线编译器，支持 70+ 种语言，包括 Java、Python、C++、JavaScript。
  * [OnlineCompiler.io](https://onlinecompiler.io/) - 支持 46 种语言的在线编译器和代码执行 API。编辑器免费无需登录，免费 API 计划每月 10 万次运行。
  * [OnlineGDB](https://onlinegdb.com) - 免费在线 IDE，支持 40+ 种语言，预装大量库；还有调试、编译选项、教程和问答页！
  * [pterocos](https://pterocos.eu.org) - 面向前端开发者的免费开源浏览器编码环境。用 VS Code 级编辑器（monaco）写 HTML、CSS 和 JS，实时预览，支持 scss/typeScript/babel，另有用于调试和建议的 AI 聊天助手。所有项目保存到本地存储。永久免费——无需账号。
  * [Paiza](https://paiza.cloud/en/) - 在浏览器中开发 Web 应用，无需任何配置。免费计划提供 1 台服务器，24 小时生命周期、每天 4 小时运行时长，2 核 CPU、2GB 内存、1GB 存储。
  * [PHPSandbox](https://phpsandbox.io/) - PHP 在线开发环境
  * [RunMat](https://runmat.com/sandbox) - 浏览器内 GPU 加速数值计算 IDE。编写运行 MATLAB 语法的 .m 文件，通过 WebAssembly 和 WebGPU 自动 GPU 加速。无需安装、账号或许可费。开源运行时，支持 CLI、NPM 包和 Jupyter 内核。
  * [SoloLearn](https://code.sololearn.com) - 适合运行代码片段的云端编程试验场。支持多种编程语言。运行代码无需注册，但在平台保存代码需要注册。还为初学者和中级程序员提供免费课程。
  * [stackblitz.com](https://stackblitz.com/) - 在线/云代码 IDE，创建、编辑和部署全栈应用。支持任何流行的基于 NodeJs 的前后端框架。新建项目短链：[https://node.new](https://node.new)。
  * [Sublime Text](https://www.sublimetext.com/) - Sublime Text 是流行、多用途、高度可定制的文本编辑器，用于编码和文本编辑。
  * [Visual Studio Code](https://code.visualstudio.com/) - 重新定义并优化的代码编辑器，专为构建和调试现代 Web 与云应用。由 Microsoft 开发。
  * [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/) - 全功能 IDE，数千扩展，跨平台应用开发（可下载 iOS 和 Android 的 Microsoft 扩展）、桌面、Web 和云开发，多语言支持（C#、C++、JavaScript、Python、PHP 等）。
  * [VSCodium](https://vscodium.com/) - 社区驱动、无遥测/跟踪、自由许可的 Microsoft VSCode 编辑器二进制发行版
  * [wakatime.com](https://wakatime.com/) - 通过文本编辑器插件量化你的编码活动指标，受限计划免费。
  * [Wave Terminal](https://waveterm.dev/) - Wave 是开源跨平台终端，工作流无缝衔接。任何内容都可内联渲染。保存会话和历史。基于开放 Web 标准。支持 MacOS 和 Linux。

**[⬆️ 返回目录](#目录)**

## 分析事件与统计

  * [A7s](https://a7s.ai/) - 面向 AI 代理时代的 Web 分析，分开追踪人类和 AI 流量、收入归因、GSC SEO 雷达和远程 MCP 服务器。免费层含 5 个站点、每月 10 万人类浏览量、不计费的 AI 流量和自定义事件，以及永久每日汇总。
  * [amplitude.com](https://amplitude.com/) - 每月 100 万个事件，最多 2 个应用
  * [AppFit](https://appfit.io) - AppFit 是全面的分析与产品管理工具，便于跨平台无缝管理分析和产品更新。免费计划含每月 10,000 个事件、产品日志和每周洞察。
  * [Aptabase](https://aptabase.com) - 开源、隐私友好、简单的移动和桌面应用分析。提供 Swift、Kotlin、React Native、Flutter、Electron 等众多 SDK。每月 20,000 个事件以内免费。
  * [Avo](https://avo.app/) - 简化分析发布工作流。单一事实源的追踪计划、类型安全的分析追踪库、应用内调试器和数据可观测性，在发布前捕捉所有数据问题。2 名工作区成员免费，数据可观测性回溯 1 小时。
  * [Beampipe.io](https://beampipe.io) - Beampipe 是简单、注重隐私的 Web 分析。最多 5 个域名、每月 1 万次浏览免费。
  * [Cabin](https://withcabin.com) - 隐私优先、无 Cookie 的 Web 分析，带每页碳排放估算和供 AI 助手使用的 MCP 服务器。免费计划：1 个站点、每月 1 万次浏览。
  * [Clicky](https://clicky.com) - 网站分析平台。免费计划 1 个网站、3000 次浏览分析。
  * [counter.dev](https://counter.dev) - 简单因而隐私友好的 Web 分析。免费或随意捐赠。
  * [Datasense](https://usedatasense.com/) - Web 分析，带 JavaScript 错误追踪、目标和收入归因。免费计划：1 个站点、每月 5,000 个事件。
  * [DevDome](https://devdome.com) - 面向 WordPress 的无 Cookie Web 分析，把人类访客与机器人和 AI 爬虫分开统计。免费计划：站点不限、每月 5 万人类浏览量、90 天数据保留。
  * [DocBeacon](https://docbeacon.io) - 安全文档分享，带文档追踪和参与度分析。免费计划支持最多 20 份 PDF（单份最大 10MB）、10 个联系人、每份文档 2 次分享，含浏览、下载、时长和参与度的基础分析。
  * [Dwh.dev](https://dwh.dev) - 数据云可观测性方案（Snowflake）。个人用途免费。
  * [Expensify](https://www.expensify.com/) - 费用报销，个人报销审批工作流免费
  * [Fivetran](https://www.fivetran.com/) - 反向 ETL 与运营分析平台。把数据仓库中的 10 个字段同步到 Salesforce、Zendesk、Amplitude 等 60+ 种 SaaS。
  * [getinsights.io](https://getinsights.io) - 注重隐私、无 Cookie 的分析，每月 3000 个事件以内免费。
  * [Gizmo Analytics](https://gizmoanalytics.io/) - 面向管理众多站点者的简单分析。手动安装或让 Claude/Cursor 代劳。每月 1 万个事件以内免费。
  * [GoatCounter](https://www.goatcounter.com/) - GoatCounter 是开源 Web 分析平台，提供托管服务（非商业用途免费）或自托管应用。目标是提供易用、有意义、隐私友好的 Web 分析，作为 Google Analytics 或 Matomo 的替代。免费层限非商业用途，含站点不限、6 个月数据保留、每月 10 万次浏览。
  * [Google Analytics](https://analytics.google.com/) - Google Analytics
  * [heap.io](https://heap.io) - 自动捕捉 iOS 或 Web 应用中的每个用户行为。每月 1 万个会话以内免费。
  * [Hightouch](https://hightouch.com/) - Hightouch 是反向 ETL 平台，帮你把客户数据从数据仓库同步到 CRM、营销和支持工具。免费层提供 1 个同步目的地。
  * [HitKeep](https://hitkeep.com/) - 注重隐私的开源 Web 与产品分析平台，免费云计划含 3 个网站、3 名团队成员、60 天数据保留、AI 分析、目标、漏斗、事件和点击。
  * [Hotjar](https://contentsquare.com/) - 网站分析与报告。免费计划每天 2000 次浏览。每天 100 个快照（容量上限 300）。3 个快照热图可存 365 天。团队成员不限。另有应用内和独立问卷、带截图的反馈组件。免费层可创建 3 份问卷和 3 个反馈组件，每月收集 20 条回复。
  * [Lyssna](https://www.lyssna.com/) - 在真实用户上测试设计和样机并追踪访客。免费计划含快速研究不限、3 个席位、15 条自招募测试或问卷回复。
  * [Mixpanel](https://mixpanel.com/) - 每月 10 万追踪用户，数据历史和席位不限，美国或欧盟数据驻留
  * [Moesif](https://www.moesif.com) - REST 和 GraphQL 的 API 分析。（每月 50 万次 API 调用以内免费）
  * [PostHog](https://posthog.com) - 完整产品分析套件，每月 100 万追踪事件以内免费。另提供应用内问卷不限，每月 250 条回复。
  * [Pug](https://pug.sh) - 开源产品分析，带自动捕捉、趋势、漏斗、留存、用户路径和统一用户画像。免费计划含每月 10 万个事件、1 年数据保留。
  * [Repohistory](https://repohistory.com) - 精美仪表盘，追踪超过 14 天的 GitHub 仓库流量历史。免费计划可监控单个仓库的流量。
  * [Row Zero](https://rowzero.com) - 极速互联电子表格。直连数据库、S3 和 API。即时导入、分析、绘图和分享数百万行。3 个（永久）免费工作簿。
  * [RudderStack](https://rudderstack.com/) - 事件流式传输到 200+ 个目的地和数据仓库，另有反向 ETL。附带供 AI 代理使用的 MCP 服务器和 CLI。每月 25 万个事件永久免费。
  * [Rybbit](https://rybbit.io) - Google Analytics 的开源无 Cookie 替代品，直观 10 倍。免费计划每月 3,000 个事件。
  * [Seline](https://seline.so) - Seline 是简单私密的网站与产品分析。无 Cookie、轻量、独立。免费计划含每月 3,000 个事件，可用全部功能，如仪表盘、用户旅程、漏斗等。
  * [Spreelytics](https://spreelytics.com) - 隐私优先的网站与产品分析 SaaS，可追溯收入来源。免费计划：每月 100 万个事件、项目和团队成员不限，含仪表盘、目标、漏斗、AI 爬虫、收入等大部分所需功能。
  * [StatCounter](https://statcounter.com/) - 网站访客分析。免费计划分析最近 500 名访客。
  * [Stats4U](https://www.stats4u.net/) - 自 2006 年起在波兰运营的访客计数器和网站统计服务。站长选择计数器样式、复制代码粘贴到网站即可；无需账号。免费且无付费计划。隐私优先：Stats4U 不设 Cookie，计数数据在运营者位于欧盟的自有服务器上处理。
  * [Statsig](https://statsig.com) - 横跨分析、特性开关和 A/B 测试的一体化平台。每月 100 万计量事件以内免费。
  * [TraceLog](https://tracelog.io/) - 面向电商的 AI 分析。用自然语言提问分析数据，获得可落地建议，用 AI 洞察增长收入。每月 1 万个事件以内免费。
  * [Trackingplan](https://www.trackingplan.com/) - 自动检测数字分析、营销数据和像素问题，维护最新追踪计划，促进无缝协作。可部署到真实流量的生产环境，或无需写代码为回归测试添加分析覆盖。
  * [TrackWith Dicloud](https://dicloud.net/trackwith-privacy-focused-analytics/) - 免费轻量、注重隐私的 Google Analytics 替代品。浏览量、访客、页面热图和目标追踪均不限。最多 3 个域名免费，每域名 600 次会话回放。
  * [TruVisits](https://truvisits.app) - 隐私优先的 Web 与产品分析平台，只统计人类访问、排除机器人，带目标、漏斗、旅程、错误和供 AI 助手使用的 MCP。免费计划：站点不限、每月 25,000 人类浏览量（前 30 天 50,000），6 个月数据保留。
  * [Umami](https://umami.is/) - 简单、快速、注重隐私的 Google Analytics 开源替代品。

**[⬆️ 返回目录](#目录)**

## 访客会话录制

  * [FullStory.com](https://www.fullstory.com) - 每月 1,000 个会话，1 个月数据保留，3 个用户席位。更多信息见[这里](https://help.fullstory.com/hc/en-us/articles/360020623354-FullStory-Free-Edition)。
  * [howuku.com](https://howuku.com) - 追踪用户交互、参与和事件。每月 5,000 次访问以内免费
  * [inspectlet.com](https://www.inspectlet.com/) - 1 个网站每月 2,500 个会话免费
  * [LogRocket.com](https://www.logrocket.com) - 每月 1,000 个会话，30 天保留，错误追踪、实时模式
  * [Microsoft Clarity](https://clarity.microsoft.com/) - 会话录制完全免费，"无流量限制"、无项目限制、无抽样
  * [mouseflow.com](https://mouseflow.com/) - 1 个网站每月 500 个会话免费
  * [OpenReplay.com](https://www.openreplay.com) - 开源会话回放，带用于 Bug 复现的开发者工具、用于实时支持的实时会话和产品分析套件。每月 1000 个会话，全功能可用，7 天保留。
  * [Reactflow.com](https://www.reactflow.com/) - 每站点：每天 1,000 次浏览、3 个热图、3 个组件、免费 Bug 追踪
  * [smartlook.com](https://www.smartlook.com/) - Web 和移动应用免费套餐（每月 1500 个会话）、3 个热图、1 个漏斗、1 个月数据历史
  * [UXtweak.com](https://www.uxtweak.com/) - 录制并观看访客如何使用你的网站或应用。小项目免费不限时

**[⬆️ 返回目录](#目录)**

## 国际手机号验证API与SDK

  * [CheckThatPhone](https://checkthatphone.com) - 美国和加拿大号码的手机号验证与运营商查询 API。绑卡后每月 500 次免费 API 查询
  * [numverify](https://numverify.com/) - 全球手机号验证与查询 JSON API。每月 100 次 API 请求
  * [veriphone](https://veriphone.io/) - 免费、快速、可靠的全球手机号验证 JSON API。每月 1000 次请求

**[⬆️ 返回目录](#目录)**

## 支付与账单集成

  * [Adapty.io](https://adapty.io/) - 一站式方案，开源 SDK，为 iOS、Android、React Native、Flutter、Unity 或 Web 应用集成移动应用内订阅。月收入 1 万美元以内免费。
  * [AllRatesToday](https://allratestoday.com) - 150+ 种货币的实时中间市场汇率，提供官方 JavaScript、Python 和 PHP SDK。免费层每月 300 次 HTTPS 请求。
  * [Autumn](https://useautumn.com/) - 面向 SaaS 的账单基础设施：定价模型、权益、用量追踪和收银台。免费计划含每月 25,000 账单额、10,000 客户和 1000 万次 API 请求。
  * [BillDog.io](https://billdog.io/) - 应用内订阅付费墙、A/B 测试、产品分析和消息，提供 iOS、Android、React Native、Flutter、Unity 和 Web SDK。每月追踪收入 3000 美元以内、每月 100 万分析事件免费。
  * [Canjean](https://canjean.com/exchange-rate-api) - 150+ 种货币的免费汇率 API，JSON、CSV 和纯文本格式，无需 API 密钥或注册。
  * [Churnkey](https://churnkey.co) - 面向订阅业务的取消流程（已开源）、流失指标和收入分析。永久免费。
  * [Currencyapi](https://currencyapi.com) - 免费货币换算与汇率数据 API。个人用途每月 300 次请求免费，每分钟 10 次。
  * [CurrencyApi](https://currencyapi.net/) - 法币和加密货币实时汇率，JSON 和 XML 交付。免费层每月 1,250 次 API 请求。
  * [CurrencyFreaks](https://currencyfreaks.com/) - 提供当前和历史货币汇率。免费 DEVELOPER 计划每月 1000 次请求。
  * [currencylayer](https://currencylayer.com/) - 为你的业务提供可靠汇率和货币换算，每月 100 次 API 请求免费。
  * [exchangerate-api.com](https://www.exchangerate-api.com) - 易用的货币换算 JSON API。免费层每天更新一次，每月限 1,500 次请求。
  * [FraudLabsPRO](https://www.fraudlabspro.com) - 帮商家防范支付欺诈和拒付。免费 Micro 计划每月 500 次查询。
  * [FxRatesAPI](https://fxratesapi.com) - 提供实时和历史汇率。免费层需署名。
  * [Moesif API Monetization](https://www.moesif.com/) - 通过按用量计费从 API 创收。可连接 Stripe、Chargebee 等。免费层每月 30,000 个事件。
  * [ParityVend](https://www.ambeteco.com/ParityVend/) - 根据访客位置自动调整定价（购买力平价），拓展全球业务、触达新市场。免费计划每月 7,500 次 API 请求。
  * [Qonversion](https://qonversion.io/) - 一体化跨平台订阅管理平台，提供分析、A/B 测试、Apple Search Ads、远程配置和增长工具，优化应用内购买与变现。兼容 iOS、Android、React Native、Flutter、Unity、Cordova、Stripe 和 Web。每月追踪收入 1 万美元以内免费。
  * [RevenueCat](https://www.revenuecat.com/) - 应用内购买和订阅的托管后端（iOS 和 Android）。每月追踪收入 2500 美元以内免费。
  * [UsageRail](https://usagerail.com/) - 为付费 API 提供 API 密钥、速率限制、配额和按用量计费，在你自己的服务器内校验，无需网关。每月计费额 1,000 美元以内、每月 100 万次请求免费。
  * [vatlayer](https://vatlayer.com/) - 即时 VAT 税号验证和欧盟 VAT 税率 API，每月 100 次 API 请求免费

**[⬆️ 返回目录](#目录)**

## Docker相关

  * [Appish](https://appi.sh/) - 只需 docker push 即可托管演示用 Docker 容器。免费层含 1 个槽位，会话 2 小时。
  * [Container Registry Service](https://container-registry.com/) - 基于 Harbor 的容器管理方案。免费层私有仓库 1GB 存储。
  * [Docker Hub](https://hub.docker.com) - 1 个免费私有仓库、公共仓库不限，构建和存储 Docker 镜像
  * [quay.io](https://quay.io/) - 构建和存储容器镜像，免费公共仓库不限
  * [ttl.sh](https://ttl.sh/) - 匿名临时 Docker 镜像仓库

**[⬆️ 返回目录](#目录)**

## 开发者博客站点

  * [AyeDot](https://ayedot.com/) - 以现代多媒体短格式迷你博客的形式，免费向世界分享你的想法、知识和故事。
  * [BearBlog](https://bearblog.dev/) - 极简、Markdown 驱动的博客和建站工具。
  * [Dev.to](https://dev.to/) - 程序员分享想法、互相帮助成长的地方。
  * [Hashnode](https://hashnode.com/) - 面向开发者的省心博客软件！
  * [Medium](https://medium.com/) - 对你在乎的事思考得更深。
  * [JustBlogged](https://justblogged.com) - 免费博客平台，支持自定义域名，全球访问快速。

**[⬆️ 返回目录](#目录)**

## 评论平台

  * [GraphComment](https://graphcomment.com/) - GraphComment 是评论平台，帮你把网站受众变成活跃社区。
  * [IntenseDebate](https://intensedebate.com/) - 功能丰富的评论系统，适用于 WordPress、Tumblr、Blogger 等众多网站平台。
  * [Remarkbox](https://www.remarkbox.com/) - 开源托管评论平台，量力付费，"几个域名上 1 名版主，完全控制行为和外观"
  * [Utterances](https://utteranc.es/) - 基于 GitHub Issue 的轻量评论组件。用 GitHub Issue 承载博客评论、Wiki 页面等！

**[⬆️ 返回目录](#目录)**

## 截图API

  * [ApiFlash](https://apiflash.com) - 基于 AWS Lambda 和 Chrome 的截图 API。支持整页、截取时机和视口尺寸控制。
  * [microlink.io](https://microlink.io/) - 把任何网站变成数据：元标签规范化、精美链接预览、抓取能力或截图即服务。每天 50 次请求免费。
  * [PhantomJsCloud](https://PhantomJsCloud.com) - 浏览器自动化和页面渲染。免费层每天最多 500 页。自 2017 年起提供免费层。
  * [Ironfang Render](https://ironfang.com/render) - 位于英国的截图、PDF、图片、二维码和片段渲染 API，带可复用模板和签名 URL。每月 250 次免费渲染，无需支付信息即可开始。
  * [screenshotbase.com](https://screenshotbase.com) - 每月 300 次免费截图。从任意 URL 截图。快速、免费、可扩展。
  * [screenshotlayer.com](https://screenshotlayer.com/) - 捕捉任意网站的高度可定制快照。每月 100 次快照免费
  * [screenshotmachine.com](https://www.screenshotmachine.com/) - 每月捕捉 100 张快照，png、gif 和 jpg，支持整页捕捉，不仅限于首页
  * [Screenshot Scout](https://screenshotscout.com/) - 面向开发者的截图 API。一次请求从任意 URL 获得干净、可直接用于生产的截图。免费计划每月 200 张截图，永久有效。
  * [Shotpipe](https://shotpipe.io) - 为静态站点打造的截图和 Open Graph 图片 API。免费层每月 100 次渲染，无需信用卡。缓存渲染免费。
  * [thumbnail.ws](https://thumbnail.ws) - 生成网站缩略图的 API。每月 1,000 次请求免费。
  * [localscreenshot](https://localscreenshot.com) - 截图 API，把任何公开页面变成图片或 PDF，来自 227 个国家，自动隐藏 Cookie 横幅、广告和聊天组件。也可作为 MCP 服务器运行，让 AI 代理自主截图。免费计划每月 50 张截图，无需信用卡。
  * [Shotlane](https://shotlane.dev) - 用当前版 Chrome 渲染任意网页的截图、干净 Markdown 和 PDF。可隐藏 Cookie 横幅、广告和其他弹窗，还有众多选项。免费账号每月 100 积分，无需信用卡。
  * [ScreenshotEngine](https://www.screenshotengine.com) - 与众不同的截图 API，单个 GET 请求即可返回图片、滚动视频、PDF 或自动更新截图，支持整页捕捉、CSS 选择器捕捉和广告/Cookie 横幅拦截。免费计划每月 50 张截图、每分钟 5 次请求，无需信用卡。

**[⬆️ 返回目录](#目录)**

## Flutter相关与无Mac构建iOS应用

  * [CodeMagic](https://codemagic.io/) - Codemagic 是全托管的移动应用 CI/CD。用基于 GUI 的 CI/CD 工具构建、测试和部署。免费层每月 500 分钟免费时长，Mac Mini 实例 2.3GHz、8GB 内存。
  * [FlutLab](https://flutlab.io/) - FlutLab 是现代 Flutter 在线 IDE，是创建、调试和构建跨平台项目的最佳场所。用 Flutter 构建 iOS（无需 Mac）和 Android 应用。
  * [FlutterFlow](https://flutterflow.io/) - FlutterFlow 是基于浏览器的拖拽界面，用 Flutter 构建移动应用。

**[⬆️ 返回目录](#目录)**

## 隐私管理

  * [Concord](https://www.concord.tech/) - 完整数据隐私平台，含同意管理、隐私请求处理（DSAR）和数据映射。免费层含核心同意管理功能，还为经验证的开源项目免费提供更高级计划。
  * [Cookiefirst](https://cookiefirst.com/) - Cookie 横幅、审计和多语言同意管理方案。免费层提供一次性扫描和单个横幅。
  * [Iubenda](https://www.iubenda.com/) - 隐私与 Cookie 政策及同意管理。免费层提供受限的隐私和 Cookie 政策及 Cookie 横幅。
  * [Ketch](https://www.ketch.com/) - 同意管理与隐私框架工具。免费层提供大部分功能，访客数有限。

**[⬆️ 返回目录](#目录)**

## 杂项

  * [BinShare.net](https://binshare.net) - 创建并分享代码或二进制。可分享为精美图片（如 Twitter/Facebook 帖子）或链接（如聊天或论坛）。
  * [Blynk](https://blynk.io) - 带 API 的 SaaS，控制、构建和评估 IoT 设备。免费 Developer 计划 5 台设备，免费云和数据存储。另有移动应用。
  * [cron-job.org](https://cron-job.org) - 在线定时任务服务。任务数量不限，免费。
  * [Cronhooks](https://cronhooks.io/) - 调度定时或周期性 Webhook。免费计划允许 5 个临时调度。
  * [FOSSA](https://fossa.com/) - 可扩展的端到端第三方代码管理、许可合规和漏洞管理。
  * [Hook Relay](https://www.hookrelay.dev/) - 为你的应用无痛添加 Webhook 支持：代劳队列、退避重试和日志。免费计划每天 100 次投递、14 天保留、3 个 hook 端点。
  * [newreleases.io](https://newreleases.io/) - 通过邮件、Slack、Telegram、Discord 和自定义 Webhook 接收新版本通知，覆盖 GitHub、GitLab、Bitbucket、Python PyPI、Java Maven、Node.js NPM、Node.js Yarn、Ruby Gems、PHP Packagist、.NET NuGet、Rust Cargo 和 Docker Hub。
  * [PDFMonkey](https://www.pdfmonkey.io/) - 在仪表盘管理 PDF 模板，用动态数据调用 API，下载你的 PDF。每月 20 份免费文档。
  * [Pika Code Screenshots](https://pika.style/templates/code-image) - 从代码片段和 VSCode（通过扩展）创建精美可定制的截图。
  * [QuickType.io](https://quicktype.io/) - 从 JSON、模式和 GraphQL 快速自动生成模型/类/类型/接口和序列化器，在任何编程语言中快速安全地处理数据。把 JSON 转换成任意语言的优美类型安全代码。
  * [readme.com](https://readme.com/) - 轻松制作精美文档，开源项目免费。
  * [redirect.pizza](https://redirect.pizza/) - 轻松管理重定向，支持 HTTPS。免费计划含 10 个源、每月 10 万次命中。
  * [redirection.io](https://redirection.io/) - 面向业务、营销和 SEO 的 HTTP 重定向管理 SaaS 工具。
  * [redirs.com](https://www.redirs.com/) - 简易域名重定向，带自动 SSL、分析和 URL 路径转发。基础用途免费（最多 5 个域名）。
  * [RedirHub](https://www.redirhub.com/) - API 优先的 URL 重定向基础设施，带自定义域名服务器、边缘网络、HTTPS 和主动链接监控。免费计划含 2 个主机名、每月 10 万次请求、自动 SSL、路径转发和 REST API 访问。
  * [ReqBin](https://reqbin.com/) - 在线发送 HTTP 请求。常用请求方法含 GET、POST、PUT、DELETE 和 HEAD。支持请求头和 Token 认证。含保存请求的基础登录系统。
  * [Smartcar API](https://smartcar.com) - 汽车 API：定位、获取油量、电量、里程表、解锁/锁门等。
  * [Splainly](https://splainly.app) - 为销售和营销需求创建产品讲解视频。视频免费创建，可下载或继续托管在 Splainly。会带小水印，5 美元可去除。
  * [Sunrise and Sunset](https://sunrisesunset.io/api/) - 获取给定经纬度的日出日落时间。
  * [superfeedr.com](https://superfeedr.com/) - 实时符合 PubSubHubbub 规范的订阅源、导出、分析。免费（定制能力较少）
  * [SurveyMonkey.com](https://www.surveymonkey.com) - 创建在线问卷，在线分析结果。免费计划每份问卷仅允许 10 个问题、100 条回复。
  * [SYNCDATE](https://syncdate.app) - Google 日历双向同步。免费层：2 个账号，事件不限。
  * [Versionfeeds](https://versionfeeds.com) - 为你喜爱的软件发布定制 RSS 订阅源。在一个订阅源里获取编程语言、库或心爱工具的最新版本。（前 3 个订阅源免费）
  * [Keeper.sh](https://www.keeper.sh) - 日历同步工具，让工作、个人、商务或学生日历保持同步。最多 2 个日历、3 个连接免费，还可让代理或脚本读取和修改日历，每天最多 25 次调用。

**[⬆️ 返回目录](#目录)**

## 远程桌面工具

  * [Parsec](https://parsec.app/) - 个人用途可在不限数量设备上免费安装，单台设备最多同时 20 个连接。（适合游戏/低延迟工作）
  * [AnyDesk](https://anydesk.com) - 3 台设备免费，会话数量和时长不限
  * [Getscreen.me](https://getscreen.me) - 2 台设备免费，会话数量和时长不限
  * [RemSupp](https://remsupp.com) - 按需支持和设备永久访问（免费每天 2 个会话）
  * [RustDesk](https://rustdesk.com/) - 面向所有人的开源虚拟/远程桌面基础设施！
  * [StarDesk](https://www.stardesk.net) - 面向工作和游戏的免费远程桌面，跨 Windows、macOS、iOS 和 Android 的 4K HDR/144fps 串流。
  * [DeviceView](https://deviceview.ai) - 通过点对点 WebRTC 直接在浏览器中对 Android、iOS、Windows、macOS 和 Linux（含 Wayland）设备进行无人值守远程查看和控制，另有自愈设备群自动化。5 台设备以内免费。

**[⬆️ 返回目录](#目录)**

## 其他免费资源

  * [get.localhost.direct](https://get.localhost.direct) - 更好的 `*.localhost.direct` 通配符公共 CA 签名 SSL 证书，用于 localhost 开发，支持子域名
  * [GitHub Education](https://education.github.com/pack) - 面向学生的免费服务合集。需注册。
  * [Glob tester](https://globster.xyz/) - 设计和测试 glob 模式的网站，还提供学习 glob 模式的资源。
  * [Killer Coda](https://killercoda.com/) - 浏览器内交互式试验场，学习 Linux、Kubernetes、容器、编程、DevOps、网络
  * [Microsoft 365 Developer Program](https://developer.microsoft.com/microsoft-365/dev-program) - 获取免费沙箱、工具和构建 Microsoft 365 平台方案所需的其他资源。订阅为 90 天可续期的 [Microsoft 365 E5 订阅](https://www.microsoft.com/microsoft-365/enterprise/e5)（不含 Windows）。只要保持开发活跃（通过遥测数据和算法衡量）即可续期。
  * [MySQL Visual Explain](https://mysqlexplain.com) - 易懂且免费的 MySQL EXPLAIN 输出可视化器，优化慢查询。
  * [RedHat for Developers](https://developers.redhat.com) - 开发者专属免费使用 Red Hat 产品，包括 RHEL、OpenShift、CodeReady 等。仅限个人计划。另提供免费电子书参考。
  * [sandbox.httpsms.com](https://sandbox.httpsms.com) - 免费收发测试短信。
  * [SimpleBackups.com](https://simplebackups.com/) - 服务器和数据库（MySQL、PostgreSQL、MongoDB）备份自动化服务，直接存入云存储（AWS、DigitalOcean 和 Backblaze）。1 个备份免费。
  * [SimpleRestore](https://simplerestore.io) - 省心的 MySQL 备份恢复。无需代码或服务器，把 MySQL 备份恢复到任意远程数据库。
  * [SnapShooter](https://snapshooter.com/) - 面向 DigitalOcean、AWS、LightSail、Hetzner 和 Exoscale 的备份方案，支持数据库、文件系统和应用直接备份到 S3 类存储。免费计划 1 个资源每日备份。
  * [VPS Snaps](https://vpssnaps.com) - 跨 8 家云厂商的自动服务器备份和快照，存入你自己的存储桶或 Google Drive。免费计划：1 台服务器、每日备份，无需信用卡。

**[⬆️ 返回目录](#目录)**

## 周易星盘专区

九重居（jiuchongju.com）系列站点导航，涵盖周易命理、星盘排盘、黄道日历与开发者工具，全部免费在线使用。

  * [九重居主站](https://www.jiuchongju.com) - 周易命理、星盘排盘、古籍术数书籍门户。
  * [免费在线算命系统](https://iching.jiuchongju.com) - 周易算命系统，提供免费在线算命服务。
  * [命理分析移动版](https://m.iching.jiuchongju.com) - 八字排盘、星座运势、灵签抽签，移动端命理分析工具。
  * [黄道日历](https://huangdao.tool.jiuchongju.com) - 黄道日历查询工具，宜忌择吉一目了然。
  * [ModelHub 大模型价格追踪](https://model.tool.jiuchongju.com) - 各大厂商大模型 API 价格与免费额度追踪对比。
  * [开发者免费资源大全](https://tool.jiuchongju.com) - 本站，面向开发者的 SaaS/PaaS/IaaS 免费层服务清单，支持中英文双语。

### 开源项目（GitHub）

以下项目开源在 [github.com/duducat2026](https://github.com/duducat2026)，欢迎 Star 与贡献：

  * [周易大师 Agent Skill](https://github.com/duducat2026/zhouyi-master-skill) - 49 项易学功能（八字、六爻、奇门遁甲、紫微斗数等），兼容 ClawHub / Claude Skills / skills.sh。
  * [星盘大师 Agent Skill](https://github.com/duducat2026/astro-skill) - 本命排盘与星座运势 Agent 技能，兼容 OpenClaw / ClawHub / Claude Skills。
  * [周易大师 DeepSeek Harness 插件](https://github.com/duducat2026/dsh-zhouyi-master) - 36 个 MCP 工具承载 49 项易学功能，支持 BYOK。
  * [星盘大师 DeepSeek Harness 插件](https://github.com/duducat2026/dsh-astro) - 星盘排盘 MCP 桥接与 SKILL.md。
  * [Drama Mill 短剧工厂](https://github.com/duducat2026/drama-mill) - 多租户 AI 短剧自动化生产平台：导入小说，一键完成剧本→资产→分镜→图片→视频→成片，失败可暂停、续跑、重试。
  * [GEO 生成式引擎优化](https://github.com/duducat2026/geo-optimizer) - 开源 GEO 工具链与多用户平台：评测网站在 11 个 AI 搜索引擎中的可见性，LLM 内容生成、6 平台导出、排名监控，AGPL-3.0。
  * [free-for-dev 双语版](https://github.com/duducat2026/free-for-dev) - 本清单站点源码，中英文双语，自托管于 tool.jiuchongju.com。

**[⬆️ 返回目录](#目录)**