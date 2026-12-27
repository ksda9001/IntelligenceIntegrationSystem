# IntelligenceIntegrationSystem — 情报整合系统

[English](README_EN.md)

以公开 RSS 数据为起点的新闻采集、清洗、AI 摘要分析、评分筛选、发布和归档系统（OSINT）。可供维护者管理抓取模块、查看处理结果和查询历史数据。

## 第一次使用前：明确数据流与配置

假设目标是把自己管理的测试 RSS 中的一篇虚构文章，变成可在本地管理页查看的摘要和评分。先确认以下环境，不直接启动仓库中的整套新闻抓取任务。

| 步骤 | 实际配置位置 | 预期结果 |
| --- | --- | --- |
| 准备本地数据 | config.json 中的 intelligence_hub.mongodb | 指向专门的测试数据库，不连接已有生产库 |
| 审核公开信息源 | CrawlTasks、collector 配置 | 使用明确授权的测试源，关闭不需要的采集任务 |
| 如需启用摘要 | intelligence_hub.ai_service | 填入本人获授权的服务信息；只提交虚构文章，外部模型请求可能产生费用 |
| 管理页 | intelligence_hub_web_service.service | 按实际服务地址访问；不要误用示例地址为生产地址 |

从 [config_example.json](config_example.json) 复制配置文件后逐项核对；切勿将真实密钥提交到 Git。先启动 Hub，再在授权、隔离环境中启用一条采集任务。若页面尚无文章，先确认采集端是否已向 Hub 提交，随后查看缓存/归档和分析日志；如果模型输出格式不符合校验规则，应检查所用模型与 prompts.py 的一致性，而不是盲目重复提交。模型评分不能替代来源核查。

## 阅读导航

- [原理与实现](#原理与实现)：采集、IntelligenceHub、分析、网页发布与存储。
- [环境配置及部署运行](#环境配置及部署运行)：Python、MongoDB、Playwright、配置、登录与启动。
- [其它工具](#其它工具) · [已接入的网站](#已接入的网站) · [意见和建议](#意见和建议)。

**部署边界：** 以下内容来自仓库及保留的上游说明，未在本次文档维护中运行服务。请先在本地测试数据库和合法公开信息源上验证；模型生成内容和评分并非事实核查结论，转载时需尊重来源使用条款和版权。

情报整合系统：通过抓取主流新闻网站的公开新闻，并使用AI进行分析和评分的情报系统。属于OSINT的一种。

上游项目：[SleepySoft/IntelligenceIntegrationSystem](https://github.com/SleepySoft/IntelligenceIntegrationSystem/tree/dev)。本仓库为其代码副本/衍生版本，请参阅上游归属及 [Apache 2.0 许可证](LICENSE)。

## 起因

现在的新闻素质堪忧，特别是国内媒体。

+ 一方面现代社会每日产生的新闻数量巨大，并且参杂着毫无情报价值的水文。

+ 另一方面媒体看重点击量，所以标题成为了吸引点击的工具而非事件的概括。

我一直认为，公开信息中有四成只需要看标题，有两成看总结即可，而只有不到一成的信息有阅读全文的必要。而剩下的三成都是垃圾。

既然媒体们自己不体面，那么我来让新闻体面。

## 原理与实现

本程序核流程为：抓取 -> 提交到情报中心 -> 清洗、AI分析 -> 筛选并重发布 -> 归档

程序的结构如下：

### 抓取

> 本程序只通过RSS抓取公开新闻，原因在于这类新闻抓取难度小（本身就是给RSS阅读器的公开信息），且法律风险低。

程序中由[ServiceEngine.py](ServiceEngine.py)**启动**并驱动[CrawlTasks](CrawlTasks)目录下的抓取模块，
该服务框架会监控该目录下的文件更新并重新加载更新后的模块。

当前各个抓取模块主要通过[CommonFeedsCrawFlow.py](Workflow/CommonFeedsCrawFlow.py)这个通用流程进行抓取并将抓取内容提交到IntelligenceHub。
抓取模块通过partial构建偏函数供抓取流程调用。

当前实现的抓取方式有：

+ [RequestsScraper.py](Scraper/RequestsScraper.py)：用以抓取简单的内容。最快，但对于动态网页来说抓取不到。
+ [PlaywrightRawScraper.py](Scraper/PlaywrightRawScraper.py)：使用Playwright的无头浏览器抓取 ，速度一般，能抓取到一些requests抓取不到的网页。
+ [PlaywrightRenderedScraper.py](Scraper/PlaywrightRenderedScraper.py)：同是无头浏览器方案，但等待网页渲染完成，最慢，但成功率最高。
+ [Crawl4AI.py](Scraper/Crawl4AI.py)：未实现。

### IntelligenceHub

+ [IntelligenceHub.py](IntelligenceHub.py)（IHub）：程序的核心。所有的信息都会提交汇总至此，由该模块进行处理、分析、归档，并提供查询功能。
+ [IntelligenceHubWebService.py](IntelligenceHubWebService.py)：为IHub提供网络服务的模块，包括API、网页发布和鉴权。

+ [IntelligenceHubStartup.py](IntelligenceHubStartup.py)：初始化所有子组件、IntelligenceHub和IntelligenceHubWebService。
+ [IntelligenceHubLauncher.py](IntelligenceHubLauncher.py)：IHub的**启动**器，选用合适的backend载入IntelligenceHubWebService的wsgi_app，
  > [20250910] 提供Flask原生、waitress、gunicorn三种WSGI服务器，默认服务器为waitress。
  > 
  > 注意gunicorn仅支持Linux。
  > 
  > 该文件不包含业务代码，几乎全部由AI生成，没有阅读的必要。如果对启动原理不理解，可以去搜索WSGI的机制。

> IHub的处理流程请参见：[IIS_Diagram.drawio](doc/IIS_Diagram.drawio)

### 分析

+ [prompts.py](prompts.py)

情报分析的所有prompt。程序中的dict校验和该prompt指示的输出格式紧密相关，如果prompt改变，那么校验规则同样需要改变。

已知的问题为：

1. 该prompt在小模型（甚至于65b）上表现不佳。
> 在小模型上AI通常不按规定格式输出，有可能是prompt + 文章内容太长，使AI无法集中注意力的缘故。
> 
> 正式部署的环境使用的是满血云服务，这是一笔不小的开支。

2. AI评分还是过于宽松，没有达到我的期望。
> 对于一些非情报新闻，AI还是给出了6分的评价，尽管我在prompt中强调不含情报的数据应该抛弃，但效果不佳。
> 
> 对于情报的评分偏高，我理想中80%的新闻应当处于6分及以下的区间。

+ [IntelligenceAnalyzerProxy.py](ServiceComponent/IntelligenceAnalyzerProxy.py)

> AI分析实现的主要文件。调用AI Client，组织数据、使用prompt进行分析，并解析和返回结果。

+ [OpenAIClient.py](Tools/OpenAIClient.py)

> OpenAI兼容的API Client

+ [AIServiceRotator.py](ServiceComponent/AIServiceRotator.py)
+ [AiServiceBalanceQuery.py](Tools/AiServiceBalanceQuery.py)

> 分析服务可根据正常授权的 API 额度和余额进行选择。请仅使用自己合法拥有、由服务提供商授权的 API 凭据。
> 
> 这两个模块实现查询余额，并根据余额情况对Token进行自动选择和轮转的功能。


### 内容发布

如前所述，网络服务由[IntelligenceHubWebService.py](IntelligenceHubWebService.py)提供。包含以下内容：

+ 登录与鉴权
    > 由 WebServiceAccessManager 和 [UserManager.py](ServiceComponent%2FUserManager.py) 进行管理。其中：
    >  
    > + API Token位于配置文件中：[config_example.json](config_example.json)
    > + 登录与注销的页面分别为：'/login'，'/logout'

+ WebAPI
    > '/api'接口：采用 [ArbitraryRPC.py](MyPythonUtility/ArbitraryRPC.py) ，不用额外编码或配置即可调用Stub的所有函数，同时支持任意层次的转发调用。
    > 
    > '/collect'接口：旧设计，未来可能会被弃用。
    >

+ 网页
    > 不使用前后端的架构，所有内容由服务器生成。包括以下文件：
    > 
    > [PostManager.py](ServiceComponent/PostManager.py)：根据 [posts](posts) 目录下的markdown文件生成HTML。
    > 
    > [ArticleRender.py](ServiceComponent/ArticleRender.py)：文章页面。
    > 
    > [ArticleListRender.py](ServiceComponent/ArticleListRender.py)：文章列表页面。
    > 
    > [ArticleQueryRender.py](ServiceComponent/ArticleQueryRender.py)：文章查询页面。
    > 
    > [ArticleTableRender.py](ServiceComponent/ArticleTableRender.py)：文章列表项。
    > 

### 存储

程序会生成以下内容：

+ 情报存储（主要）
  > MongoDB，数据库名：IntelligenceIntegrationSystem。包含两个记录：
  > + intelligence_cached：Collector提交的采集到的原始新闻数据。
  > + intelligence_archived：经过处理并归档的数据。

+ 向量数据库
  > 供向量查询，保留。
  > 
  > 如果开启，会存储于：[IntelligenceIndex](IntelligenceIndex)目录

+ 鉴权信息
  > 文件：[Authentication.db](Authentication.db)
  > 
  > 供 [UserManager.py](ServiceComponent/UserManager.py) 使用，可通过 [UserManagerConsole.py](Scripts/UserManagerConsole.py) 工具进行管理。

+ 抓取内容
  > 目录：[content_storage](content_storage)
  > 
  > 分网站和RSS子项二级目录，可以通过查看抓取内容对抓取脚本进行问题分析。

+ 对话内容
  > 目录：[conversion](conversion)
  > 
  > 和AI的沟通记录，可以通过查看记录对AI分析的效果进行评估。

+ 生成网页
  > 目录：[generated](templates/generated)
  > 
  > [PostManager.py](ServiceComponent/PostManager.py) 生成的网页

## 环境配置及部署运行

#### 程序部署

```
# Clone this project to your local
git clone https://github.com/ksda9001/IntelligenceIntegrationSystem.git

# Enter this project dir
cd IntelligenceIntegrationSystem

# This repository uses its default main branch

# Important: Fetch sub modules
git submodule update --init --recursive

# Suggest python 3.10
python -m venv .venv

# Switch to venv
.venv/Scripts/activate.bat

# Install dependency
pip install -r requirements.txt

# If has dependency issue when using upper command
pip install -r requirements_freeze.txt

# ------------------------------------------------------------------------------------
# ! Before launching program, you should do some config first (read following section)
# ------------------------------------------------------------------------------------

# After pip install. Install playwright's headless browser
playwright install chromium

# Run main service
python IntelligenceHubLauncher.py

# Run collectors
python ServiceEngine.py
```

#### 程序以外的配置

+ 重要：将 config_example.json 复制为 config.json，按照实际情况更改配置（默认能启动，但不能进行分析）。
> 
> 配置主要在 [IntelligenceHubStartup.py](IntelligenceHubStartup.py) 中载入，阅读该文件可以知道各配置项的用法。
> 
> 如果想使用AI进行情报分析，需要配置 ai_service 项，包括token。
> 
> 如需使用多个已授权的服务凭据，请按实际配置字段审核 ai_service_rotator，不要使用来源不明的账户或密钥。
> 
> 对于抓取外网新闻，需要配置 global_site_proxy。
> 

+ 重要：运行 [UserManagerConsole.py](Scripts/UserManagerConsole.py) ，按提示增加一个用户，设置密码。

#### 使用

+ 程序运行后，打开 [localhost:5000/login](http://localhost:5000/login) 输入刚才配置的账号密码进入后台页面。

+ 打开[localhost:5000](http://localhost:5000)则是无密码的公开页面。


## 其它工具

+ MongoDB工具
  > https://www.mongodb.com/try/download/database-tools
  > 
  > 用于导入/导出 MongoDB 记录，可以配合[mongodb_exporter.py](Scripts/mongodb_exporter.py)一系列脚本使用。


## 已接入的网站

```js
{ domain: "voanews.com", nameCN: "美国之音", country: "USA", flag: "🇺🇸", accessibleInChina: false },
{ domain: "bbc.com", nameCN: "英国广播公司", country: "UK", flag: "🇬🇧", accessibleInChina: false },
{ domain: "cbc.ca", nameCN: "加拿大广播公司", country: "Canada", flag: "🇨🇦", accessibleInChina: false },
{ domain: "rfi.fr", nameCN: "法国国际广播电台", country: "France", flag: "🇫🇷", accessibleInChina: false },
{ domain: "dw.com", nameCN: "德国之声", country: "Germany", flag: "🇩🇪", accessibleInChina: false },
{ domain: "abc.net.au", nameCN: "澳大利亚广播公司", country: "Australia", flag: "🇦🇺", accessibleInChina: false },
{ domain: "elpais.com", nameCN: "国家报", country: "Spain", flag: "🇪🇸", accessibleInChina: false },
{ domain: "investing.com", nameCN: "英为财情", country: "International", flag: "🌍", accessibleInChina: true },
{ domain: "aljazeera.com", nameCN: "半岛电视台", country: "Qatar", flag: "🇶🇦", accessibleInChina: true },
{ domain: "aa.com.tr", nameCN: "阿纳多卢通讯社", country: "Turkey", flag: "🇹🇷", accessibleInChina: true },
{ domain: "nhk.or.jp", nameCN: "日本广播协会", country: "Japan", flag: "🇯🇵", accessibleInChina: true },
{ domain: "xinhuanet.com", nameCN: "新华社", country: "China", flag: "🇨🇳", accessibleInChina: true },
```


## 意见和建议

如果有意见和建议，可以到这个讨论下留言：[https://zhuanlan.zhihu.com/p/1957783829684154704](https://zhuanlan.zhihu.com/p/1957783829684154704)

或者可以加入wx讨论组：

![img.png](doc/wx_group_qr.png)
