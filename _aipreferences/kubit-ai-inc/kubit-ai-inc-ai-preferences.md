---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: The FUP also strictly prohibits the use of any software, including devices, scripts, bots, automated processes, or any other means or processes (including crawlers, browser plug-ins and add-ons, or any other technology or manual work) to scrape Kubit content, data, and products and services made available through Kubit Services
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
    x-probed: https://www.kubit.ai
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
name: Kubit AI
provenance_date: '2026-11-09'
provider_name: Kubit AI
provider_slug: kubit-ai-inc
slug: kubit-ai-inc-ai-preferences
source_date: '2026-11-09'
source_filename: kubit-ai-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kubit.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kubit AI\naid: kubit-ai-inc\nurl: https://kubit.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: The FUP also strictly prohibits the use of any software, including devices, scripts, bots, automated processes,\n    or any other means or processes (including crawlers, browser plug-ins and add-ons, or any other technology or\n    manual work) to scrape Kubit content, data, and products\
  \ and services made available through Kubit Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.kubit.ai\n"
source_yaml_url: https://artifacts.apis.io/kubit-ai-inc/ai-preferences/kubit-ai-inc-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Kubit AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Analytics
- Product Analytics
- Data Warehouse
- LLM Observability
- MCP
- Agent Analytics
- OpenTelemetry
- DevOps
---
