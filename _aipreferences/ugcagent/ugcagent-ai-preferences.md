---
api_specs:
- filename: ugcagent-messages-api-openapi.yml
  format: yaml
  label: UGC Agent Messages API
  slug: ugcagent-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugcagent/openapi/ugcagent-messages-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: using automated access outside supported interfaces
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
    llms_txt_url: https://ugcagent.app/llms.txt
    x-probed: https://ugcagent.app
  train_ai:
    stance: conditional
    text: use the Service to train a competing model without written permission
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: UGC Agent
provenance_date: '2026-11-10'
provider_name: UGC Agent
provider_slug: ugcagent
slug: ugcagent-ai-preferences
source_date: '2026-11-10'
source_filename: ugcagent-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ugcagent.app/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: UGC Agent\naid: ugcagent\nurl: https://ugcagent.app/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Service to train a competing model without written permission\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: using automated access outside supported interfaces\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ugcagent.app/llms.txt\n\
  \  x-probed: https://ugcagent.app\n"
source_yaml_url: https://artifacts.apis.io/ugcagent/ai-preferences/ugcagent-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from UGC Agent's own page on 2026-11-10.
synthetic: false
tags:
- Company
- UGC
- Marketing
- Data
- Creators
---
