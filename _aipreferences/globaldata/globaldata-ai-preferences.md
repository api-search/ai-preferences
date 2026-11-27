---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: conduct any systematic or automated data collection activities, including scraping, data mining, extraction, or harvesting, either on or in relation to the website, any services or via our AI-powered tools.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: executing predefined workflows, searching the public web; summarising content; and processing User Data
  signals:
    ai_txt_url: https://www.globaldata.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.globaldata.com
  train_ai:
    stance: prohibited
    text: User Data and outputs of any AI-powered tools are not used by GlobalData to train our AI-powered tools or any third-party’s general-purpose AI models.
  train_genai:
    stance: prohibited
    text: User Data and outputs of any AI-powered tools are not used by GlobalData to train our AI-powered tools or any third-party’s general-purpose AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: GlobalData
provenance_date: '2026-11-09'
provider_name: GlobalData
provider_slug: globaldata
slug: globaldata-ai-preferences
source_date: '2026-11-09'
source_filename: globaldata-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.globaldata.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GlobalData\naid: globaldata\nurl: https://www.globaldata.com/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: User Data and outputs of any AI-powered tools are not used by GlobalData to train our AI-powered tools or\n    any third-party’s general-purpose AI models.\ntrain_genai:\n  stance: prohibited\n  text: User Data and outputs of any AI-powered tools are not used by GlobalData to train our AI-powered tools or\n    any third-party’s general-purpose AI models.\nai_use:\n  stance: allowed\n  text: executing predefined workflows, searching the public web; summarising content;\
  \ and processing User Data\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: conduct any systematic or automated data collection activities, including scraping, data mining, extraction,\n    or harvesting, either on or in relation to the website, any services or via our AI-powered tools.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://www.globaldata.com/ai.txt\n  llms_txt_url: null\n  x-probed: https://www.globaldata.com\n"
source_yaml_url: https://artifacts.apis.io/globaldata/ai-preferences/globaldata-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from GlobalData's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Market Intelligence
- Business Intelligence
- Data
- Analytics
- MCP
- Agents
- Company Data
- Deals
- News
- Patents
- Research
- Financial Services
- Energy
- Mining
---
