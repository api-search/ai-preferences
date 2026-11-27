---
api_specs:
- filename: agentkey-openapi-generated.yml
  format: yaml
  label: AgentKey API
  slug: agentkey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentkey/openapi/_ae-authored/agentkey-openapi-generated.yml
- filename: agentkey-install-api-openapi.yml
  format: yaml
  label: AgentKey (Data API Layer) Install API
  slug: agentkey-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentkey/openapi/agentkey-install-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Engage in unauthorized automated access to platforms that prohibit such access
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
    llms_txt_url: https://agentkey.app/llms.txt
    x-probed: https://agentkey.app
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
name: AgentKey (Data API Layer)
provenance_date: '2026-11-09'
provider_name: AgentKey (Data API Layer)
provider_slug: agentkey
slug: agentkey-ai-preferences
source_date: '2026-11-09'
source_filename: agentkey-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentkey.app/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentKey (Data API Layer)\naid: agentkey\nurl: https://agentkey.app/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Engage in unauthorized automated access to platforms that prohibit such access\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentkey.app/llms.txt\n  x-probed:\
  \ https://agentkey.app\n"
source_yaml_url: https://artifacts.apis.io/agentkey/ai-preferences/agentkey-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AgentKey (Data API Layer)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Integration
- Artificial Intelligence
- Automation
---
