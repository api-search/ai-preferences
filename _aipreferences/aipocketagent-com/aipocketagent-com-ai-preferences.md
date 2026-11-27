---
api_specs:
- filename: aipocketagent-com-v1-openapi.json
  format: json
  label: Pocket Agent — Public REST API V1 API
  slug: pocket-agent-public-rest-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aipocketagent-com/openapi/_original/aipocketagent-com-v1-openapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Outbound messages and actions wait for your approval, and you're responsible for what you approve.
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
    llms_txt_url: https://aipocketagent.com/llms.txt
    x-probed: https://aipocketagent.com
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
name: Pocket Agent
provenance_date: '2026-11-09'
provider_name: Pocket Agent
provider_slug: aipocketagent-com
slug: aipocketagent-com-ai-preferences
source_date: '2026-11-09'
source_filename: aipocketagent-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aipocketagent.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pocket Agent\naid: aipocketagent-com\nurl: https://aipocketagent.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Outbound messages and actions wait for your approval, and you're responsible for what you approve.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aipocketagent.com/llms.txt\n\
  \  x-probed: https://aipocketagent.com\n"
source_yaml_url: https://artifacts.apis.io/aipocketagent-com/ai-preferences/aipocketagent-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Pocket Agent's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Business
- Software-as-a-Service
- Productivity
---
