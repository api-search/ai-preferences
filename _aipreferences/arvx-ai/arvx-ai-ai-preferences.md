---
api_specs:
- filename: arvx-ai-readings-api-openapi.yml
  format: yaml
  label: ARVX Readings API
  slug: arvx-ai-readings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arvx-ai/openapi/arvx-ai-readings-api-openapi.yml
- filename: arvx-ai-records-api-openapi.yml
  format: yaml
  label: ARVX Records API
  slug: arvx-ai-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arvx-ai/openapi/arvx-ai-records-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Your Product may request Readings automatically only for one identified Requesting User who has switched that feature on, and you must authenticate that user.
  agent_onboarding:
    stance: prohibited
    text: An account must be opened, and these terms accepted, by a person; software or an AI agent may not do either on anyone's behalf.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Readings are processed by the AI providers listed on the providers page
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://arvx.ai/llms.txt
    x-probed: https://arvx.ai
  train_ai:
    stance: prohibited
    text: We never use Material, Readings or Sealed Records to train any AI model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ARVX
provenance_date: '2026-11-09'
provider_name: ARVX
provider_slug: arvx-ai
slug: arvx-ai-ai-preferences
source_date: '2026-11-09'
source_filename: arvx-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developer.arvx.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ARVX\naid: arvx-ai\nurl: https://developer.arvx.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We never use Material, Readings or Sealed Records to train any AI model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Readings are processed by the AI providers listed on the providers page\nagent_onboarding:\n  stance: prohibited\n  text: An account must be opened, and these terms accepted, by a person; software or an AI agent may not do either\n    on anyone's behalf.\nagent_actions:\n  stance: conditional\n  text: Your Product may request Readings\
  \ automatically only for one identified Requesting User who has switched\n    that feature on, and you must authenticate that user.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://arvx.ai/llms.txt\n  x-probed: https://arvx.ai\n"
source_yaml_url: https://artifacts.apis.io/arvx-ai/ai-preferences/arvx-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from ARVX's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
