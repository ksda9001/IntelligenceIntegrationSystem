# IntelligenceIntegrationSystem — News intelligence aggregation

[简体中文](README.md)

An OSINT-oriented system for collecting public RSS/news sources, cleaning content, analyzing and scoring articles with AI, selecting items for publication, and archiving them for later query.

This repository retains material from the upstream [SleepySoft/IntelligenceIntegrationSystem](https://github.com/SleepySoft/IntelligenceIntegrationSystem/tree/dev). See the original attribution and [Apache License 2.0](LICENSE).

## First use: trace the data flow before startup

Suppose you have one invented news article in a test RSS feed you control and want its summary and rating available in a local management page. Check the environment first, rather than launching the entire historical news collector set.

| Step | Actual configuration area | Expected outcome |
| --- | --- | --- |
| Local data | intelligence_hub.mongodb in config.json | Points to an isolated test database, not existing production data |
| Authorized feeds | CrawlTasks and collector settings | Use an explicitly authorized test source, with unnecessary collectors disabled |
| Optional summary | intelligence_hub.ai_service | Your own authorized service credentials and synthetic article; external model calls may incur charges |
| Admin page | intelligence_hub_web_service.service | Open the configured service address, not an assumed production endpoint |

Copy [config_example.json](config_example.json), then review its actual fields. Never commit real keys. Start the Hub, then enable just one authorized test collector in an isolated environment. If the page remains empty, confirm collector submission before checking cached/archive records and analysis logs. If the output fails validation, check the model and prompts.py before retrying. Scores do not replace source verification.

## Motivation

Large daily news volumes and click-oriented headlines can make it difficult to identify useful information. The project explores filtering titles, generating summaries, and retaining selected articles. Model summaries and scores are aids, not verified factual judgments; respect original sources and republication rights.

## Architecture

```text
Public RSS sources → collectors → IntelligenceHub
    → cleaning and AI analysis → filtering and publication → archive
```

| Component | Role |
| --- | --- |
| [ServiceEngine.py](ServiceEngine.py), [CrawlTasks](CrawlTasks) | Runs collectors and reloads changed modules |
| [CommonFeedsCrawFlow.py](Workflow/CommonFeedsCrawFlow.py) | Shared feed workflow |
| [Scraper](Scraper) | Requests and raw/rendered Playwright scraping implementations |
| [IntelligenceHub.py](IntelligenceHub.py) | Central processing, analysis, archive, query |
| [IntelligenceHubStartup.py](IntelligenceHubStartup.py) | Configuration and component initialization |
| [IntelligenceHubLauncher.py](IntelligenceHubLauncher.py) | WSGI launcher (Flask, Waitress, Gunicorn; original docs indicate Waitress as default and Linux for Gunicorn) |
| [IntelligenceHubWebService.py](IntelligenceHubWebService.py) | Authentication, API and web publication |
| [IntelligenceAnalyzerProxy.py](ServiceComponent/IntelligenceAnalyzerProxy.py), [prompts.py](prompts.py) | AI request orchestration, prompt and validation logic |
| [OpenAIClient.py](Tools/OpenAIClient.py) | OpenAI-compatible API client |
| [AIServiceRotator.py](ServiceComponent/AIServiceRotator.py), [AiServiceBalanceQuery.py](Tools/AiServiceBalanceQuery.py) | Selection of authorized service credentials by balance |
| [PostManager.py](ServiceComponent/PostManager.py), [templates](templates), [posts](posts) | Server-rendered pages and static publication |

The [architecture diagram](doc/IIS_Diagram.drawio) describes the hub workflow. Crawl4AI is listed as unfinished in the original notes; small models may fail structured output validation or score articles too generously. Prompt changes must stay aligned with validators.

## Setup and local operation

The original project recommends Python 3.10, MongoDB, Python dependencies, and Playwright Chromium. Use an isolated development environment and authorized public sources only. This documentation update did not execute the service.

```sh
git clone https://github.com/ksda9001/IntelligenceIntegrationSystem.git
cd IntelligenceIntegrationSystem
git submodule update --init --recursive
python -m venv .venv
```

Activate the environment (Windows command prompt: `.venv\Scripts\activate.bat`; POSIX shell: `source .venv/bin/activate`), then install dependencies:

```sh
pip install -r requirements.txt
playwright install chromium
```

The [requirements_freeze.txt](requirements_freeze.txt) snapshot is available if dependency resolution needs review. Before startup:

- Copy [config_example.json](config_example.json) to an untracked local config.json. Check settings against [IntelligenceHubStartup.py](IntelligenceHubStartup.py), including test MongoDB connection and API access.
- Configure your own authorized AI-service credentials if analysis is required; never commit credentials. Review service selection and network settings for your environment.
- Run [Scripts/UserManagerConsole.py](Scripts/UserManagerConsole.py) locally to configure the intended management user.

In separate terminals, launch the hub and collectors:

```sh
python IntelligenceHubLauncher.py
python ServiceEngine.py
```

The original local setup serves the public page at [localhost:5000](http://localhost:5000) and management sign-in at [localhost:5000/login](http://localhost:5000/login). The API and regular login/logout are handled by IntelligenceHubWebService; the legacy collect endpoint may be retired. Do not expose the service publicly until authentication and access controls are reviewed.

## Storage

- MongoDB, database IntelligenceIntegrationSystem: cached/raw and archived processed articles.
- Optional vector index (IntelligenceIndex).
- Local Authentication.db for user management, generated content_storage for article material, conversion for AI interaction records, and templates/generated for rendered posts.

These are runtime data; keep them backed up and separate from source. Logs may contain sensitive request details. [MongoDB Database Tools](https://www.mongodb.com/try/download/database-tools) and [mongodb_exporter.py](Scripts/mongodb_exporter.py) are mentioned by the historical docs for export workflows.

## Sources and further reading

The original README lists VOA, BBC, CBC, RFI, DW, ABC Australia, El País, Investing.com, Al Jazeera, Anadolu Agency, NHK, and Xinhua. Availability, URLs and allowed use of feeds can change; see the [original source list](README.md#已接入的网站) and actual collector code.

Original project discussion: [Zhihu article](https://zhuanlan.zhihu.com/p/1957783829684154704). For detailed implementation notes, historical limitations, and original community links, see the [Chinese README](README.md).

## License

[Apache License 2.0](LICENSE). Preserve upstream attribution and applicable bundled dependencies' license notices.
