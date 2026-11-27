---
api_specs:
- filename: nomad-health-default-api-openapi.yml
  format: yaml
  label: Nomad Health Default API
  slug: nomad-health-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomad-health/openapi/nomad-health-default-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, other automatic device, or manual process to access the Sites for any purpose, including, without limitation, to monitor or copy our web pages or process any of the content contained on the Sites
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
    llms_txt_url: https://nomadhealth.com/llms.txt
    x-probed: https://nomadhealth.com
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
name: Nomad Health
provenance_date: '2026-11-10'
provider_name: Nomad Health
provider_slug: nomad-health
slug: nomad-health-ai-preferences
source_date: '2026-11-10'
source_filename: nomad-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nomadhealth.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nomad Health\naid: nomad-health\nurl: https://nomadhealth.com/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, other automatic device, or manual process to access the Sites for any purpose, including,\n    without limitation, to monitor or copy our web pages or process any of the content contained on the Sites\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://nomadhealth.com/llms.txt\n  x-probed: https://nomadhealth.com\n"
source_yaml_url: https://artifacts.apis.io/nomad-health/ai-preferences/nomad-health-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Nomad Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Staffing
- Job
- Marketplace
- Travel Nursing
- Allied Health
- Credentialing
- Recruiting
- Human Resources
---
