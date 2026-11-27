---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: MCP-compatible clients can request read or write actions within the permission scopes you approve.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service can generate automated replies and suggestions using third-party AI models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://askais.com/llms.txt
    x-probed: https://askais.com
  train_ai:
    stance: conditional
    text: You can train automated replies using content you provide, including web pages you ask us to crawl, files you upload such as PDF or Word documents, and question and answer pairs.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MiniCode LLC
provenance_date: '2026-11-09'
provider_name: MiniCode LLC
provider_slug: askais-com
slug: askais-com-ai-preferences
source_date: '2026-11-09'
source_filename: askais-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://askais.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MiniCode LLC\naid: askais-com\nurl: https://askais.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You can train automated replies using content you provide, including web pages you ask us to crawl, files\n    you upload such as PDF or Word documents, and question and answer pairs.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service can generate automated replies and suggestions using third-party AI models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: MCP-compatible clients\
  \ can request read or write actions within the permission scopes you approve.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://askais.com/llms.txt\n  x-probed: https://askais.com\n"
source_yaml_url: https://artifacts.apis.io/askais-com/ai-preferences/askais-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from MiniCode LLC's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Customer Service
- Live Chat
- Multilingual
- Software-as-a-Service
---
