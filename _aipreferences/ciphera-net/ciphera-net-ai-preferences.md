---
api_specs:
- filename: ciphera-net-openapi-generated.yml
  format: yaml
  label: Ciphera API
  slug: ciphera-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphera-net/openapi/_ae-authored/ciphera-net-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by automated methods ("bots") are not authorized and will be terminated.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: connect an AI assistant or other tool to them, for example through the Pulse Analytics MCP server. Each of these acts on your instruction
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ciphera.net/llms.txt
    x-probed: https://ciphera.net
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
name: Ciphera
provenance_date: '2026-11-09'
provider_name: Ciphera
provider_slug: ciphera-net
slug: ciphera-net-ai-preferences
source_date: '2026-11-09'
source_filename: ciphera-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ciphera.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ciphera\naid: ciphera-net\nurl: https://ciphera.net/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: connect an AI assistant or other tool to them, for example through the Pulse Analytics MCP server. Each\n    of these acts on your instruction\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by automated methods (\"bots\") are not authorized and will be terminated.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ciphera.net/llms.txt\n  x-probed: https://ciphera.net\n"
source_yaml_url: https://artifacts.apis.io/ciphera-net/ai-preferences/ciphera-net-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
summary_line: 2 quoted statements, read from Ciphera's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Privacy
- Security
- Europe
- Open Source
---
