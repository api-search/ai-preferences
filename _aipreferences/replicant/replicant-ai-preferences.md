---
api_specs:
- filename: replicant-replicant-api-openapi.yml
  format: yaml
  label: Replicant API
  slug: replicant-replicant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicant/openapi/replicant-replicant-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: null
    x-probed: https://www.replicant.com
  train_ai:
    stance: conditional
    text: Replicant may anonymize and aggregate Customer Content (as so anonymized and aggregated, “Machine Learning Data”) for the purpose of analyzing and improving the performance of the Service, including the machine learning algorithms underlying the Service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Replicant
provenance_date: '2026-11-10'
provider_name: Replicant
provider_slug: replicant
slug: replicant-ai-preferences
source_date: '2026-11-10'
source_filename: replicant-ai-preferences.yml
source_heading: AI Preferences
source_page: https://replicant.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Replicant\naid: replicant\nurl: https://replicant.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Replicant may anonymize and aggregate Customer Content (as so anonymized and aggregated, “Machine Learning\n    Data”) for the purpose of analyzing and improving the performance of the Service, including the machine learning\n    algorithms underlying the Service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.replicant.com\n"
source_yaml_url: https://artifacts.apis.io/replicant/ai-preferences/replicant-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Replicant's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Contact Center
- Conversational AI
- Customer Service
- Voice AI
- Contact Center Automation
- AI Agents
- Conversation Intelligence
---
