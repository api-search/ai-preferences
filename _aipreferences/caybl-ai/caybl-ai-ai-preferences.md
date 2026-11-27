---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to reverse engineer, scrape, or circumvent Caybl.ai's authentication, rate limits, or usage metering
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: provides a service that connects your Google Analytics account to an AI agent - such as Claude or ChatGPT - so you can ask questions about your analytics data in plain language.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://caybl.ai/llms.txt
    x-probed: https://caybl.ai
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
name: Caybl.ai
provenance_date: '2026-11-09'
provider_name: Caybl.ai
provider_slug: caybl-ai
slug: caybl-ai-ai-preferences
source_date: '2026-11-09'
source_filename: caybl-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://caybl.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Caybl.ai\naid: caybl-ai\nurl: https://caybl.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: provides a service that connects your Google Analytics account to an AI agent - such as Claude or ChatGPT\n    - so you can ask questions about your analytics data in plain language.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to reverse engineer, scrape, or circumvent Caybl.ai's authentication, rate limits, or usage metering\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://caybl.ai/llms.txt\n  x-probed: https://caybl.ai\n"
source_yaml_url: https://artifacts.apis.io/caybl-ai/ai-preferences/caybl-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Caybl.ai's own page on 2026-11-09.
synthetic: false
tags:
- Analytics
- Artificial Intelligence
- Marketing
- MCP
- Google
---
