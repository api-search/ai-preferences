---
api_specs:
- filename: 0bull-net-openapi-generated.yml
  format: yaml
  label: 0bull API
  slug: 0bull-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0bull-net/openapi/_ae-authored/0bull-net-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may run automation, including AI Agents, on Platform Accounts you own, at your own risk. You are responsible for configuring every Agent so that it stays within these Terms and the Platform's rules
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: If you set a standing allowance in your API or MCP settings, requests within that allowance are placed as orders automatically.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://0bull.net/llms.txt
    x-probed: https://0bull.net
  train_ai:
    stance: prohibited
    text: You grant us a worldwide, non-exclusive, royalty-free licence to host, store, copy, transmit, display and process Customer Content only as needed to provide the Service to you, to keep it secure, to comply with law and to enforce these Terms.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 0bull
provenance_date: '2026-11-09'
provider_name: 0bull
provider_slug: 0bull-net
slug: 0bull-net-ai-preferences
source_date: '2026-11-09'
source_filename: 0bull-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://0bull.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 0bull\naid: 0bull-net\nurl: https://0bull.net/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You grant us a worldwide, non-exclusive, royalty-free licence to host, store, copy, transmit, display and\n    process Customer Content only as needed to provide the Service to you, to keep it secure, to comply with law\n    and to enforce these Terms.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may run automation, including AI Agents, on\
  \ Platform Accounts you own, at your own risk. You are responsible\n    for configuring every Agent so that it stays within these Terms and the Platform's rules\nagent_purchases:\n  stance: conditional\n  text: If you set a standing allowance in your API or MCP settings, requests within that allowance are placed as\n    orders automatically.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://0bull.net/llms.txt\n  x-probed: https://0bull.net\n"
source_yaml_url: https://artifacts.apis.io/0bull-net/ai-preferences/0bull-net-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from 0bull's own page on 2026-11-09.
synthetic: false
tags:
- I Phone
- Rentals
- Social Media
- Automation
---
