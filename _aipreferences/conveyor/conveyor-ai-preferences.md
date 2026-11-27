---
api_specs:
- filename: conveyor-single-question-api-openapi.yml
  format: yaml
  label: Conveyor Single Question API
  slug: conveyor-single-question-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conveyor/openapi/conveyor-single-question-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not attempt to disrupt the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You permit Conveyor and any applicable Third-Party LLM Provider to use Inputs, Outputs and other Customer Content submitted to ConveyorAI as necessary to provide ConveyorAI products and features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.conveyor.com
  train_ai:
    stance: conditional
    text: Conveyor and any applicable Third-Party LLM Provider may use Service Data related to Inputs and Outputs to train or otherwise improve ConveyorAI, but only to the extent that such Service Data has been (a) anonymized
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Conveyor
provenance_date: '2026-11-09'
provider_name: Conveyor
provider_slug: conveyor
slug: conveyor-ai-preferences
source_date: '2026-11-09'
source_filename: conveyor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.conveyor.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Conveyor\naid: conveyor\nurl: https://www.conveyor.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Conveyor and any applicable Third-Party LLM Provider may use Service Data related to Inputs and Outputs\n    to train or otherwise improve ConveyorAI, but only to the extent that such Service Data has been (a) anonymized\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You permit Conveyor and any applicable Third-Party LLM Provider to use Inputs, Outputs and other Customer\n    Content submitted to ConveyorAI\
  \ as necessary to provide ConveyorAI products and features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not attempt to disrupt the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.conveyor.com\n"
source_yaml_url: https://artifacts.apis.io/conveyor/ai-preferences/conveyor-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Conveyor's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Security Questionnaire Automation
- RFP Automation
- Trust Center
- Customer Trust
- Compliance
- Knowledge Management
---
