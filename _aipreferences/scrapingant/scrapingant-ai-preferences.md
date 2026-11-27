---
api_specs:
- filename: scrapingant-scraping-api-openapi.yml
  format: yaml
  label: ScrapingAnt Scraping API
  slug: scrapingant-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapingant/openapi/scrapingant-scraping-api-openapi.yml
- filename: scrapingant-usage-api-openapi.yml
  format: yaml
  label: ScrapingAnt Usage API
  slug: scrapingant-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapingant/openapi/scrapingant-usage-api-openapi.yml
- filename: scrapingant-general-api-openapi.yml
  format: yaml
  label: ScrapingAnt General API
  slug: scrapingant-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapingant/openapi/scrapingant-general-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not use cheats, automation software, bots, hacks or any other unauthorised software designed to modify or interfere with the Site, Software and any files that are part of the Site and/or Software.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://scrapingant.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ScrapingAnt
provenance_date: '2026-11-10'
provider_name: ScrapingAnt
provider_slug: scrapingant
slug: scrapingant-ai-preferences
source_date: '2026-11-10'
source_filename: scrapingant-ai-preferences.yml
source_heading: AI Preferences
source_page: https://scrapingant.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ScrapingAnt\naid: scrapingant\nurl: https://scrapingant.com/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not use cheats, automation software, bots, hacks or any other unauthorised software designed to\n    modify or interfere with the Site, Software and any files that are part of the Site and/or Software.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://scrapingant.com\n"
source_yaml_url: https://artifacts.apis.io/scrapingant/ai-preferences/scrapingant-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ScrapingAnt's own page on 2026-11-10.
synthetic: false
tags:
- Data Extraction
- Proxies
- Web Scraping
- Browser Automation
- AI Agents
- MCP
- LLM
- Data Collection
- Web Data
---
