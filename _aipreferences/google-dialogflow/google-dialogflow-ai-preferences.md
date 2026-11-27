---
api_specs:
- filename: google-dialogflow-projects-api-openapi.yml
  format: yaml
  label: Google Dialogflow Projects API
  slug: google-dialogflow-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-dialogflow/openapi/google-dialogflow-projects-api-openapi.yml
claim_count: 2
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
    stance: conditional
    text: access or use the Services or any AI Agent (i) for High Risk Activities
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://cloud.google.com
  train_ai:
    stance: conditional
    text: will not access, use, or process Customer Data for any other purpose
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Google Dialogflow
provenance_date: '2026-11-09'
provider_name: Google Dialogflow
provider_slug: google-dialogflow
slug: google-dialogflow-ai-preferences
source_date: '2026-11-09'
source_filename: google-dialogflow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cloud.google.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Google Dialogflow\naid: google-dialogflow\nurl: https://cloud.google.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: will not access, use, or process Customer Data for any other purpose\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: access or use the Services or any AI Agent (i) for High Risk Activities\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://cloud.google.com\n"
source_yaml_url: https://artifacts.apis.io/google-dialogflow/ai-preferences/google-dialogflow-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Google Dialogflow's own page on 2026-11-09.
synthetic: false
tags:
- Agents
- Artificial Intelligence
- Chatbots
- Conversational AI
- Google Cloud
- Machine Learning
- Natural Language Processing
- Speech Recognition
- Virtual Agents
- Voice Assistant
---
