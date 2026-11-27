---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools (including bots, scrapers or harvesters) to extract data or output from Crunched services.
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
    content_signals: true
    llms_txt_url: https://www.usecrunched.com/llms.txt
    x-probed: https://www.usecrunched.com
  train_ai:
    stance: prohibited
    text: We will never collect or train on any of your spreadsheet data.
  train_genai:
    stance: prohibited
    text: Crunched does not use your spreadsheet data, metadata or backups to train generative AI models, either internally or through third‑party providers.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Crunched
provenance_date: '2026-11-09'
provider_name: Crunched
provider_slug: crunched
slug: crunched-ai-preferences
source_date: '2026-11-09'
source_filename: crunched-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.usecrunched.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Crunched\naid: crunched\nurl: https://www.usecrunched.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will never collect or train on any of your spreadsheet data.\ntrain_genai:\n  stance: prohibited\n  text: Crunched does not use your spreadsheet data, metadata or backups to train generative AI models, either internally\n    or through third‑party providers.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools (including bots, scrapers or harvesters) to extract data\
  \ or output from Crunched services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.usecrunched.com/llms.txt\n  x-probed: https://www.usecrunched.com\n"
source_yaml_url: https://artifacts.apis.io/crunched/ai-preferences/crunched-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Crunched's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Finance
- Excel
- Spreadsheets
- Financial Modeling
- Investment Banking
- Private Equity
- Management Consulting
- Productivity
---
