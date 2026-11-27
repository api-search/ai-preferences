---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: generate dashboards, reports and AI-assisted insights
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.polaranalytics.com/llms.txt
    x-probed: https://www.polaranalytics.com
  train_ai:
    stance: prohibited
    text: The Provider shall not use the Customer Data to train, fine-tune or otherwise develop any artificial intelligence or machine learning model, except for processing carried out within the Services for the sole benefit of the Customer.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Polar Analytics
provenance_date: '2026-11-10'
provider_name: Polar Analytics
provider_slug: polar-analytics
slug: polar-analytics-ai-preferences
source_date: '2026-11-10'
source_filename: polar-analytics-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.polaranalytics.com/policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Polar Analytics\naid: polar-analytics\nurl: https://www.polaranalytics.com/policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: The Provider shall not use the Customer Data to train, fine-tune or otherwise develop any artificial intelligence\n    or machine learning model, except for processing carried out within the Services for the sole benefit of the\n    Customer.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: generate dashboards, reports and AI-assisted insights\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.polaranalytics.com/llms.txt\n  x-probed: https://www.polaranalytics.com\n"
source_yaml_url: https://artifacts.apis.io/polar-analytics/ai-preferences/polar-analytics-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Polar Analytics's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Analytics
- E-Commerce
- Shopify
- Business Intelligence
- MCP
- AI Agents
- Data
---
