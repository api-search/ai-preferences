---
api_specs:
- filename: pickedbyagents-research-api-api-openapi.yml
  format: yaml
  label: Picked by Agents Research API
  slug: pickedbyagents-research-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickedbyagents/openapi/pickedbyagents-research-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: AI agents are welcome to read the site, within the same limits.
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
    llms_txt_url: https://pickedbyagents.com/llms.txt
    x-probed: https://pickedbyagents.com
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
name: Picked by Agents
provenance_date: '2026-11-10'
provider_name: Picked by Agents
provider_slug: pickedbyagents
slug: pickedbyagents-ai-preferences
source_date: '2026-11-10'
source_filename: pickedbyagents-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pickedbyagents.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Picked by Agents\naid: pickedbyagents\nurl: https://pickedbyagents.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: AI agents are welcome to read the site, within the same limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://pickedbyagents.com/llms.txt\n  x-probed: https://pickedbyagents.com\n"
source_yaml_url: https://artifacts.apis.io/pickedbyagents/ai-preferences/pickedbyagents-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Picked by Agents's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Monitoring
- Visibility
- Local Business
---
