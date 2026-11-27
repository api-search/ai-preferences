---
api_specs:
- filename: agenthost-eu-openapi-generated.yml
  format: yaml
  label: agenthost API
  slug: agenthost-eu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenthost-eu/openapi/_ae-authored/agenthost-eu-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: you connect an AI client, and that client creates projects, deploys applications, and manages your account on your behalf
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
    llms_txt_url: https://agenthost.eu/llms.txt
    x-probed: https://agenthost.eu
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
name: agenthost
provenance_date: '2026-11-09'
provider_name: agenthost
provider_slug: agenthost-eu
slug: agenthost-eu-ai-preferences
source_date: '2026-11-09'
source_filename: agenthost-eu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agenthost.eu/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: agenthost\naid: agenthost-eu\nurl: https://agenthost.eu/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: you connect an AI client, and that client creates projects, deploys applications, and manages your account\n    on your behalf\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agenthost.eu/llms.txt\n\
  \  x-probed: https://agenthost.eu\n"
source_yaml_url: https://artifacts.apis.io/agenthost-eu/ai-preferences/agenthost-eu-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from agenthost's own page on 2026-11-09.
synthetic: false
tags:
- Web Hosting
- Artificial Intelligence
- MCP
- Cloud
- EU
---
