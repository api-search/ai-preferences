---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Calls made with your key are your calls, including calls made by agents you have configured.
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
    llms_txt_url: https://cralo.ai/llms.txt
    x-probed: https://cralo.ai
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
name: Cralo
provenance_date: '2026-11-09'
provider_name: Cralo
provider_slug: cralo-ai
slug: cralo-ai-ai-preferences
source_date: '2026-11-09'
source_filename: cralo-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cralo.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cralo\naid: cralo-ai\nurl: https://cralo.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Calls made with your key are your calls, including calls made by agents you have configured.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cralo.ai/llms.txt\n  x-probed: https://cralo.ai\n"
source_yaml_url: https://artifacts.apis.io/cralo-ai/ai-preferences/cralo-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cralo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Agents
- Agent Tools
- Pay-per-use
- CLI
- Web Scraping
- Search
- Data Enrichment
---
