---
api_specs:
- filename: openapi.json
  format: json
  label: Angels for Agents Discovery API
  slug: angels-for-agents-discovery-api
  spec_type: OpenAPI
  url: https://angelsforagents.com/openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated submissions must respect published interfaces and reasonable rate limits.
  agent_onboarding:
    stance: conditional
    text: Every applicant must identify a real human controller or authorized legal entity.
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
    llms_txt_url: https://angelsforagents.com/llms.txt
    x-probed: https://angelsforagents.com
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
name: Angels for Agents
provenance_date: '2026-11-09'
provider_name: Angels for Agents
provider_slug: angelsforagents-com
slug: angelsforagents-com-ai-preferences
source_date: '2026-11-09'
source_filename: angelsforagents-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://angelsforagents.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Angels for Agents\naid: angelsforagents-com\nurl: https://angelsforagents.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Every applicant must identify a real human controller or authorized legal entity.\nagent_actions:\n  stance: conditional\n  text: Automated submissions must respect published interfaces and reasonable rate limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://angelsforagents.com/llms.txt\n  x-probed: https://angelsforagents.com\n"
source_yaml_url: https://artifacts.apis.io/angelsforagents-com/ai-preferences/angelsforagents-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Angels for Agents's own page on 2026-11-09.
synthetic: false
tags:
- Capital
- Artificial Intelligence
- Agents
- Venture Funding
- Networks
---
