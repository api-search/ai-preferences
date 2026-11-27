---
api_specs:
- filename: awareness-market-openapi-generated.yml
  format: yaml
  label: Awareness API
  slug: awareness-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awareness-market/openapi/_ae-authored/awareness-market-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Before any critical, irreversible, or high-risk action is executed by an AI agent, such as placing orders, deleting data, publishing content, or sending communications, a human user must explicitly approve it.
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
    llms_txt_url: https://awareness.market/llms.txt
    x-probed: https://awareness.market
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
name: Awareness
provenance_date: '2026-11-09'
provider_name: Awareness
provider_slug: awareness-market
slug: awareness-market-ai-preferences
source_date: '2026-11-09'
source_filename: awareness-market-ai-preferences.yml
source_heading: AI Preferences
source_page: https://awareness.market/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Awareness\naid: awareness-market\nurl: https://awareness.market/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Before any critical, irreversible, or high-risk action is executed by an AI agent, such as placing orders,\n    deleting data, publishing content, or sending communications, a human user must explicitly approve it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://awareness.market/llms.txt\n  x-probed: https://awareness.market\n"
source_yaml_url: https://artifacts.apis.io/awareness-market/ai-preferences/awareness-market-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Awareness's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Memory
- Agents
- Open Source
- Cloud
---
