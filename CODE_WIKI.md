# BettaFish (微舆) Code Wiki

> 多智能体舆情分析系统完整技术文档

## 目录

1. [项目概述](#1-项目概述)
2. [系统架构](#2-系统架构)
3. [核心模块详解](#3-核心模块详解)
4. [关键类与函数说明](#4-关键类与函数说明)
5. [依赖关系](#5-依赖关系)
6. [项目运行方式](#6-项目运行方式)
7. [配置说明](#7-配置说明)
8. [扩展开发指南](#8-扩展开发指南)

---

## 1. 项目概述

### 1.1 项目简介

**BettaFish（微舆）** 是一个从零实现的创新型多智能体舆情分析系统，旨在帮助用户破除信息茧房，还原舆情原貌，预测未来走向，辅助决策。系统采用纯Python模块化设计，支持一键式部署。

### 1.2 核心特性

- **AI驱动的全域监控**：AI爬虫集群7x24小时不间断作业，覆盖微博、小红书、抖音、快手等10+国内外关键社媒
- **超越LLM的复合分析引擎**：融合微调模型、统计模型等中间件，多模型协同工作
- **强大的多模态能力**：支持短视频内容解析、结构化多模态信息卡片提取
- **Agent"论坛"协作机制**：引入辩论主持人模型，实现链式思维碰撞与辩论
- **公私域数据无缝融合**：支持内部业务数据库与舆情数据无缝集成
- **轻量化与高扩展性框架**：纯Python模块化设计，易于扩展定制

### 1.3 技术栈

| 类别 | 技术选型 |
|------|----------|
| 后端框架 | Flask, Streamlit, FastAPI |
| LLM接口 | OpenAI API兼容格式 |
| 数据库 | PostgreSQL / MySQL (SQLAlchemy ORM) |
| 爬虫 | Playwright, MediaCrawler |
| 机器学习 | PyTorch, Transformers, Sentence-Transformers |
| 可视化 | Plotly, Matplotlib, WordCloud |
| PDF生成 | WeasyPrint |

---

## 2. 系统架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         Flask 主应用 (app.py)                     │
│                    统一管理所有子应用与API接口                      │
└─────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        │                           │                           │
        ▼                           ▼                           ▼
┌───────────────┐         ┌───────────────┐         ┌───────────────┐
│  QueryEngine  │         │  MediaEngine  │         │ InsightEngine │
│   国内外新闻   │         │  多模态内容   │         │  私有数据库   │
│   广度搜索     │         │    分析       │         │    挖掘       │
└───────────────┘         └───────────────┘         └───────────────┘
        │                           │                           │
        └───────────────────────────┼───────────────────────────┘
                                    │
                                    ▼
                        ┌───────────────────┐
                        │   ForumEngine     │
                        │   论坛协作机制     │
                        │   主持人引导辩论   │
                        └───────────────────┘
                                    │
                                    ▼
                        ┌───────────────────┐
                        │  ReportEngine     │
                        │   智能报告生成     │
                        │   多模板支持      │
                        └───────────────────┘
                                    │
                                    ▼
                        ┌───────────────────┐
                        │   MindSpider      │
                        │   社交媒体爬虫     │
                        │   数据采集系统     │
                        └───────────────────┘
```

### 2.2 一次完整分析流程

| 步骤 | 阶段名称 | 主要操作 | 参与组件 |
|------|----------|----------|----------|
| 1 | 用户提问 | Flask主应用接收查询 | Flask主应用 |
| 2 | 并行启动 | 三个Agent同时开始工作 | Query/Media/Insight Agent |
| 3 | 初步分析 | 各Agent使用专属工具进行概览搜索 | 各Agent + 专属工具集 |
| 4 | 策略制定 | 基于初步结果制定分块研究策略 | 各Agent内部决策模块 |
| 5-N | 循环阶段 | 论坛协作 + 深度研究 | ForumEngine + 所有Agent |
| N+1 | 结果整合 | Report Agent收集所有分析结果 | Report Agent |
| N+2 | IR中间表示 | 动态选择模板，多轮生成元数据 | Report Agent + 模板引擎 |
| N+3 | 报告生成 | 分块质量检测，渲染HTML报告 | Report Agent + 装订引擎 |

### 2.3 项目目录结构

```
BettaFish/
├── QueryEngine/                    # 国内外新闻广度搜索Agent
│   ├── agent.py                    # Agent主逻辑
│   ├── llms/                       # LLM接口封装
│   ├── nodes/                      # 处理节点
│   ├── tools/                      # 搜索工具集
│   ├── utils/                      # 工具函数
│   ├── state/                      # 状态管理
│   └── prompts/                    # 提示词模板
├── MediaEngine/                    # 多模态理解Agent
├── InsightEngine/                  # 私有数据库挖掘Agent
├── ReportEngine/                   # 多轮报告生成Agent
│   ├── agent.py                    # 总调度器
│   ├── core/                       # 核心功能
│   ├── ir/                         # IR契约与校验
│   ├── renderers/                  # IR渲染器
│   └── report_template/            # Markdown模板库
├── ForumEngine/                    # 论坛引擎
│   ├── monitor.py                  # 日志监控核心
│   └── llm_host.py                 # 论坛主持人LLM模块
├── MindSpider/                     # 社交媒体爬虫系统
│   ├── BroadTopicExtraction/       # 话题提取模块
│   ├── DeepSentimentCrawling/      # 深度舆情爬取模块
│   └── schema/                     # 数据库结构定义
├── SentimentAnalysisModel/         # 情感分析模型集合
├── SingleEngineApp/                # 单独Agent的Streamlit应用
├── utils/                          # 通用工具函数
├── tests/                          # 单元测试
├── app.py                          # Flask主应用入口
├── config.py                       # 全局配置文件
└── requirements.txt                # Python依赖包清单
```

---

## 3. 核心模块详解

### 3.1 QueryEngine - 国内外新闻广度搜索Agent

**职责**：负责精准信息搜索，提供最新的网络信息和实时动态。

**核心组件**：
- **DeepSearchAgent**：主类，协调搜索与分析流程
- **TavilyNewsAgency**：搜索工具集，支持6种搜索工具
- **处理节点**：FirstSearchNode, ReflectionNode, SummaryNode等

**搜索工具列表**：
| 工具名称 | 功能描述 |
|----------|----------|
| basic_search_news | 基础新闻搜索（快速、通用） |
| deep_search_news | 深度新闻分析 |
| search_news_last_24_hours | 24小时内最新新闻 |
| search_news_last_week | 本周新闻 |
| search_images_for_news | 新闻图片搜索 |
| search_news_by_date | 按日期范围搜索新闻 |

### 3.2 MediaEngine - 多模态内容分析Agent

**职责**：擅长多模态内容分析，关注媒体报道、图片、视频等视觉信息的传播效果。

**核心组件**：
- **DeepSearchAgent**：主类，处理视频/图片等多模态内容
- **BochaMultimodalSearch / AnspireAISearch**：多模态搜索工具集

**搜索工具列表**：
| 工具名称 | 功能描述 |
|----------|----------|
| comprehensive_search | 全面综合搜索（默认） |
| web_search_only | 纯网页搜索 |
| search_for_structured_data | 结构化数据查询 |
| search_last_24_hours | 24小时内最新信息 |
| search_last_week | 本周信息 |

### 3.3 InsightEngine - 私有数据库挖掘Agent

**职责**：专注于私有舆情数据库的深度挖掘和分析，提供历史数据和模式对比。

**核心组件**：
- **DeepSearchAgent**：主类，协调数据库查询与分析
- **MediaCrawlerDB**：数据库操作工具集
- **keyword_optimizer**：Qwen关键词优化中间件
- **sentiment_analyzer**：情感分析集成工具

**数据库查询工具列表**：
| 工具名称 | 功能描述 |
|----------|----------|
| search_hot_content | 查找热点内容 |
| search_topic_globally | 全局话题搜索 |
| search_topic_by_date | 按日期搜索话题 |
| get_comments_for_topic | 获取话题评论 |
| search_topic_on_platform | 平台定向搜索 |
| analyze_sentiment | 情感分析 |

### 3.4 ReportEngine - 智能报告生成Agent

**职责**：串联模板选择、布局设计、章节生成、IR装订与HTML渲染等所有子流程。

**核心组件**：
- **ReportAgent**：总调度中心
- **TemplateSelectionNode**：模板候选收集与LLM筛选
- **DocumentLayoutNode**：标题/目录/主题设计
- **WordBudgetNode**：篇幅规划与章节指令生成
- **ChapterGenerationNode**：章节级JSON生成+校验
- **HTMLRenderer**：Document IR→交互式HTML
- **PDFRenderer**：HTML→PDF导出

**报告模板**：
- 企业品牌声誉分析报告模板
- 市场竞争格局舆情分析报告模板
- 日常或定期舆情监测报告模板
- 社会公共热点事件分析报告模板
- 突发事件与危机公关舆情报告模板

### 3.5 ForumEngine - 论坛协作机制

**职责**：监控Agent发言并生成主持人引导，实现链式思维碰撞与辩论。

**核心组件**：
- **LogMonitor**：基于文件变化的智能日志监控器
- **ForumHost**：论坛主持人，使用Qwen模型引导讨论

**工作流程**：
1. 监控三个Agent的日志文件变化
2. 捕获SummaryNode的输出内容
3. 每5条Agent发言触发一次主持人发言
4. 主持人进行事件梳理、观点整合、问题引导

### 3.6 MindSpider - 社交媒体爬虫系统

**职责**：AI爬虫集群，实现数据采集与存储。

**核心模块**：
- **BroadTopicExtraction**：话题提取模块，获取热点新闻和关键词
- **DeepSentimentCrawling**：深度舆情爬取模块，多平台数据采集
- **schema**：数据库结构定义与ORM模型

**支持平台**：
| 平台代码 | 平台名称 |
|----------|----------|
| xhs | 小红书 |
| dy | 抖音 |
| ks | 快手 |
| bili | B站 |
| wb | 微博 |
| tieba | 贴吧 |
| zhihu | 知乎 |

---

## 4. 关键类与函数说明

### 4.1 DeepSearchAgent (InsightEngine/QueryEngine/MediaEngine)

```python
class DeepSearchAgent:
    """Deep Search Agent主类"""
    
    def __init__(self, config: Optional[Settings] = None):
        """初始化Agent，加载配置、LLM客户端、搜索工具集"""
        
    def research(self, query: str, save_report: bool = True) -> str:
        """
        执行深度研究
        Args:
            query: 研究查询
            save_report: 是否保存报告到文件
        Returns:
            最终报告内容
        """
        
    def execute_search_tool(self, tool_name: str, query: str, **kwargs):
        """执行指定的搜索工具"""
        
    def _generate_report_structure(self, query: str):
        """生成报告结构"""
        
    def _process_paragraphs(self):
        """处理所有段落"""
        
    def _reflection_loop(self, paragraph_index: int):
        """执行反思循环"""
```

### 4.2 ReportAgent (ReportEngine)

```python
class ReportAgent:
    """Report Agent主类"""
    
    def __init__(self, config: Optional[Settings] = None):
        """初始化Report Agent"""
        
    def generate_report(self, query: str, reports: List[Any], 
                       forum_logs: str = "", custom_template: str = "",
                       save_report: bool = True,
                       stream_handler: Optional[Callable] = None) -> str:
        """
        生成综合报告
        Args:
            query: 报告主题
            reports: 来自三个分析引擎的原始输出
            forum_logs: 论坛/协同记录
            custom_template: 用户指定的Markdown模板
            save_report: 是否保存报告
            stream_handler: 流式事件回调
        Returns:
            包含HTML内容与文件路径的字典
        """
        
    def _select_template(self, query: str, reports: List[Any], 
                        forum_logs: str, custom_template: str):
        """选择报告模板"""
        
    def _slice_template(self, template_markdown: str) -> List[TemplateSection]:
        """将模板切成章节列表"""
```

### 4.3 LogMonitor (ForumEngine)

```python
class LogMonitor:
    """基于文件变化的智能日志监控器"""
    
    def __init__(self, log_dir: str = "logs"):
        """初始化日志监控器"""
        
    def start_monitoring(self):
        """开始智能监控"""
        
    def stop_monitoring(self):
        """停止监控"""
        
    def monitor_logs(self):
        """智能监控日志文件"""
        
    def write_to_forum_log(self, content: str, source: str = None):
        """写入内容到forum.log（线程安全）"""
        
    def _trigger_host_speech(self):
        """触发主持人发言"""
```

### 4.4 ForumHost (ForumEngine)

```python
class ForumHost:
    """论坛主持人类"""
    
    def __init__(self, api_key: str = None, base_url: Optional[str] = None,
                 model_name: Optional[str] = None):
        """初始化论坛主持人"""
        
    def generate_host_speech(self, forum_logs: List[str]) -> Optional[str]:
        """
        生成主持人发言
        Args:
            forum_logs: 论坛日志内容列表
        Returns:
            主持人发言内容
        """
```

### 4.5 MindSpider (MindSpider)

```python
class MindSpider:
    """MindSpider主程序"""
    
    def __init__(self):
        """初始化MindSpider"""
        
    def run_complete_workflow(self, target_date: date = None, 
                             platforms: list = None,
                             keywords_count: int = 100, 
                             max_keywords: int = 50,
                             max_notes: int = 50, 
                             test_mode: bool = False) -> bool:
        """运行完整工作流程"""
        
    def run_broad_topic_extraction(self, extract_date: date = None,
                                   keywords_count: int = 100) -> bool:
        """运行话题提取模块"""
        
    def run_deep_sentiment_crawling(self, target_date: date = None,
                                   platforms: list = None,
                                   max_keywords: int = 50,
                                   max_notes: int = 50,
                                   test_mode: bool = False) -> bool:
        """运行深度舆情爬取模块"""
```

### 4.6 Settings (config.py)

```python
class Settings(BaseSettings):
    """全局配置；支持.env和环境变量自动加载"""
    
    # Flask服务器配置
    HOST: str = "0.0.0.0"
    PORT: int = 5000
    
    # 数据库配置
    DB_DIALECT: str = "postgresql"
    DB_HOST: str
    DB_PORT: int = 3306
    DB_USER: str
    DB_PASSWORD: str
    DB_NAME: str
    DB_CHARSET: str = "utf8mb4"
    
    # LLM配置（每个Agent独立配置）
    INSIGHT_ENGINE_API_KEY: Optional[str]
    INSIGHT_ENGINE_BASE_URL: Optional[str]
    INSIGHT_ENGINE_MODEL_NAME: str
    
    # ... 其他Agent的LLM配置
    
    # 网络工具配置
    TAVILY_API_KEY: Optional[str]
    SEARCH_TOOL_TYPE: Literal["AnspireAPI", "BochaAPI"]
    BOCHA_WEB_SEARCH_API_KEY: Optional[str]
    ANSPIRE_API_KEY: Optional[str]
```

---

## 5. 依赖关系

### 5.1 核心依赖

```txt
# Web框架
flask==2.3.3
flask-socketio==5.3.6
streamlit==1.28.1

# LLM接口
openai>=1.3.0

# 搜索API
tavily-python>=0.3.0

# 数据库
SQLAlchemy==2.0.35
asyncpg==0.29.0
pymysql==1.1.0

# 爬虫
playwright==1.45.0
beautifulsoup4>=4.12.0

# 机器学习
torch>=2.0.0
transformers>=4.30.0
sentence-transformers>=2.2.2
scikit-learn>=1.3.0

# 可视化
plotly>=5.17.0
matplotlib==3.9.0

# PDF生成
weasyprint>=60.0

# 工具库
pydantic==2.5.2
pydantic-settings==2.2.1
loguru>=0.7.0
```

### 5.2 模块依赖关系图

```
app.py (Flask主应用)
    ├── QueryEngine
    │       └── Tavily API (网络搜索)
    ├── MediaEngine
    │       └── Bocha API / Anspire API (多模态搜索)
    ├── InsightEngine
    │       ├── MediaCrawlerDB (数据库操作)
    │       ├── keyword_optimizer (关键词优化)
    │       └── sentiment_analyzer (情感分析)
    ├── ForumEngine
    │       ├── monitor (日志监控)
    │       └── llm_host (论坛主持人)
    ├── ReportEngine
    │       ├── TemplateSelectionNode
    │       ├── DocumentLayoutNode
    │       ├── WordBudgetNode
    │       ├── ChapterGenerationNode
    │       └── HTMLRenderer / PDFRenderer
    └── MindSpider
            ├── BroadTopicExtraction
            └── DeepSentimentCrawling
                    └── MediaCrawler (爬虫核心)
```

---

## 6. 项目运行方式

### 6.1 Docker部署（推荐）

```bash
# 1. 复制配置文件
cp .env.example .env

# 2. 编辑.env文件，配置数据库和LLM

# 3. 启动所有服务
docker compose up -d

# 4. 访问系统
# http://localhost:5000
```

### 6.2 源码启动

```bash
# 1. 创建虚拟环境
conda create -n bettafish python=3.11
conda activate bettafish

# 2. 安装依赖
pip install -r requirements.txt

# 3. 安装Playwright浏览器驱动
playwright install chromium

# 4. 配置环境变量
cp .env.example .env
# 编辑.env文件

# 5. 启动主应用
python app.py

# 访问 http://localhost:5000
```

### 6.3 单独启动某个Agent

```bash
# 启动QueryEngine
streamlit run SingleEngineApp/query_engine_streamlit_app.py --server.port 8503

# 启动MediaEngine
streamlit run SingleEngineApp/media_engine_streamlit_app.py --server.port 8502

# 启动InsightEngine
streamlit run SingleEngineApp/insight_engine_streamlit_app.py --server.port 8501
```

### 6.4 爬虫系统单独使用

```bash
cd MindSpider

# 项目初始化
python main.py --setup

# 运行话题提取
python main.py --broad-topic

# 运行完整爬虫流程
python main.py --complete --date 2024-01-20

# 仅运行深度爬取（指定平台）
python main.py --deep-sentiment --platforms xhs dy wb
```

### 6.5 命令行报告生成工具

```bash
# 基本使用
python report_engine_only.py

# 指定报告主题
python report_engine_only.py --query "土木工程行业分析"

# 跳过PDF生成
python report_engine_only.py --skip-pdf

# 显示详细日志
python report_engine_only.py --verbose
```

---

## 7. 配置说明

### 7.1 数据库配置

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| DB_HOST | 数据库主机 | your_db_host |
| DB_PORT | 数据库端口 | 3306 |
| DB_USER | 数据库用户名 | - |
| DB_PASSWORD | 数据库密码 | - |
| DB_NAME | 数据库名称 | - |
| DB_CHARSET | 数据库字符集 | utf8mb4 |
| DB_DIALECT | 数据库类型 | postgresql |

### 7.2 LLM配置

每个Agent可独立配置LLM：

| Agent | 配置前缀 | 推荐模型 |
|-------|----------|----------|
| Insight Agent | INSIGHT_ENGINE_ | Kimi (kimi-k2) |
| Media Agent | MEDIA_ENGINE_ | Gemini (gemini-2.5-pro) |
| Query Agent | QUERY_ENGINE_ | DeepSeek (deepseek-chat) |
| Report Agent | REPORT_ENGINE_ | Gemini (gemini-2.5-pro) |
| Forum Host | FORUM_HOST_ | Qwen (qwen-plus) |
| Keyword Optimizer | KEYWORD_OPTIMIZER_ | Qwen (qwen-plus) |

### 7.3 搜索工具配置

| 配置项 | 说明 |
|--------|------|
| TAVILY_API_KEY | Tavily搜索API密钥 |
| SEARCH_TOOL_TYPE | 搜索工具类型 (AnspireAPI/BochaAPI) |
| BOCHA_WEB_SEARCH_API_KEY | 博查搜索API密钥 |
| ANSPIRE_API_KEY | Anspire搜索API密钥 |

### 7.4 Agent行为参数

```python
# InsightEngine参数
DEFAULT_SEARCH_TOPIC_GLOBALLY_LIMIT_PER_TABLE = 50
DEFAULT_GET_COMMENTS_FOR_TOPIC_LIMIT = 500
MAX_REFLECTIONS = 3
MAX_PARAGRAPHS = 6

# ReportEngine参数
CHAPTER_JSON_MAX_ATTEMPTS = 3
MAX_CONTENT_LENGTH = 500000
```

---

## 8. 扩展开发指南

### 8.1 添加新的搜索工具

```python
# 在对应Engine的tools/search.py中添加新工具

class NewSearchTool:
    def search_new_method(self, query: str, **kwargs):
        """新的搜索方法"""
        # 实现搜索逻辑
        pass
```

### 8.2 添加新的报告模板

1. 在 `ReportEngine/report_template/` 目录下创建新的Markdown模板
2. 模板使用标准Markdown格式，支持变量占位符
3. Agent会自动识别并选择合适的模板

### 8.3 接入自定义业务数据库

```python
# 1. 在config.py中添加数据库配置
BUSINESS_DB_HOST = "your_business_db_host"
BUSINESS_DB_PORT = 3306
BUSINESS_DB_USER = "your_business_user"
BUSINESS_DB_PASSWORD = "your_business_password"
BUSINESS_DB_NAME = "your_business_database"

# 2. 在InsightEngine/tools/中创建自定义工具
class CustomBusinessDBTool:
    def search_business_data(self, query: str, table: str):
        """查询业务数据"""
        pass

# 3. 在InsightEngine/agent.py中集成
class DeepSearchAgent:
    def __init__(self, config=None):
        self.custom_db_tool = CustomBusinessDBTool()
```

### 8.4 更换情感分析模型

```python
# 系统支持多种情感分析方法：

# 1. 多语言情感分析
cd SentimentAnalysisModel/WeiboMultilingualSentiment
python predict.py --text "文本内容" --lang "zh"

# 2. BERT中文微调模型
cd SentimentAnalysisModel/WeiboSentiment_Finetuned/BertChinese-Lora
python predict.py --text "文本内容"

# 3. 传统机器学习方法
cd SentimentAnalysisModel/WeiboSentiment_MachineLearning
python predict.py --model_type "svm" --text "文本内容"
```

### 8.5 自定义Agent行为

```python
# 修改对应Engine的utils/config.py

class Config:
    max_reflections = 2           # 反思轮次
    max_search_results = 15       # 最大搜索结果数
    max_content_length = 8000     # 最大内容长度
```

---

## 附录

### A. API接口列表

| 接口路径 | 方法 | 说明 |
|----------|------|------|
| `/` | GET | 主页 |
| `/api/status` | GET | 获取所有应用状态 |
| `/api/start/<app_name>` | GET | 启动指定应用 |
| `/api/stop/<app_name>` | GET | 停止指定应用 |
| `/api/output/<app_name>` | GET | 获取应用输出 |
| `/api/search` | POST | 统一搜索接口 |
| `/api/config` | GET/POST | 配置管理 |
| `/api/system/status` | GET | 系统启动状态 |
| `/api/system/start` | POST | 启动完整系统 |
| `/api/system/shutdown` | POST | 关闭系统 |
| `/api/forum/log` | GET | 获取论坛日志 |
| `/api/report/generate` | POST | 生成报告 |

### B. 错误码说明

| 错误码 | 说明 |
|--------|------|
| 200 | 成功 |
| 400 | 请求参数错误 |
| 500 | 服务器内部错误 |

### C. 日志文件位置

| 日志文件 | 说明 |
|----------|------|
| logs/insight.log | InsightEngine日志 |
| logs/media.log | MediaEngine日志 |
| logs/query.log | QueryEngine日志 |
| logs/forum.log | ForumEngine日志 |
| logs/report.log | ReportEngine日志 |

---

**文档版本**: v1.0  
**最后更新**: 2025-05-19  
**项目版本**: v1.2.1
