---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 利用者は、ChatGPT や Claude などの AI アプリを、当サービスの出品の機能につなげることができます。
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
    llms_txt_url: null
    x-probed: https://chiemem.com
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
name: Chiemem
provenance_date: '2026-11-09'
provider_name: Chiemem
provider_slug: chiemem-com
slug: chiemem-com-ai-preferences
source_date: '2026-11-09'
source_filename: chiemem-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chiemem.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chiemem\naid: chiemem-com\nurl: https://chiemem.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 利用者は、ChatGPT や Claude などの AI アプリを、当サービスの出品の機能につなげることができます。\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://chiemem.com\n"
source_yaml_url: https://artifacts.apis.io/chiemem-com/ai-preferences/chiemem-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Chiemem's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Prompts
- Artificial Intelligence
- Generative AI
- Digital Content
- Japan
- MCP
---
