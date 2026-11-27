---
api_specs:
- filename: time-doctor-openapi-generated.yml
  format: yaml
  label: Time Doctor API
  slug: time-doctor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/time-doctor/openapi/_ae-authored/time-doctor-openapi-generated.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.timedoctor.com/llms.txt
    x-probed: https://www.timedoctor.com
  train_ai:
    stance: allowed
    text: Time Doctor uses anonymized Customer Data to train machine learning algorithms with the goal of enhancing the functionality and efficiency of Time Doctor’s services.
  train_genai:
    stance: allowed
    text: (e) improve conversational artificial intelligence
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Time Doctor
provenance_date: '2026-11-10'
provider_name: Time Doctor
provider_slug: time-doctor
slug: time-doctor-ai-preferences
source_date: '2026-11-10'
source_filename: time-doctor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.timedoctor.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Time Doctor\naid: time-doctor\nurl: https://www.timedoctor.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Time Doctor uses anonymized Customer Data to train machine learning algorithms with the goal of enhancing\n    the functionality and efficiency of Time Doctor’s services.\ntrain_genai:\n  stance: allowed\n  text: (e) improve conversational artificial intelligence\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.timedoctor.com/llms.txt\n  x-probed: https://www.timedoctor.com\n"
source_yaml_url: https://artifacts.apis.io/time-doctor/ai-preferences/time-doctor-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Time Doctor's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Time Tracking
- Workforce Management
- Productivity
- Artificial Intelligence
---
