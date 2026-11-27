---
api_specs:
- filename: crawlora-net-openapi-generated.yml
  format: yaml
  label: crawlora-net API
  slug: crawlora-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlora-net/openapi/_ae-authored/crawlora-net-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: If you connect Crawlora to an AI assistant or other third-party client, for example through MCP with OAuth, that client can make requests as your account.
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
    llms_txt_url: https://crawlora.net/llms.txt
    x-probed: https://crawlora.net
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
name: crawlora-net
provenance_date: '2026-11-09'
provider_name: crawlora-net
provider_slug: crawlora-net
slug: crawlora-net-ai-preferences
source_date: '2026-11-09'
source_filename: crawlora-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://crawlora.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: crawlora-net\naid: crawlora-net\nurl: https://crawlora.net/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: If you connect Crawlora to an AI assistant or other third-party client, for example through MCP with OAuth,\n    that client can make requests as your account.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://crawlora.net/llms.txt\n  x-probed: https://crawlora.net\n"
source_yaml_url: https://artifacts.apis.io/crawlora-net/ai-preferences/crawlora-net-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from crawlora-net's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Web Scraping
- Artificial Intelligence
- Data
- MCP
---
