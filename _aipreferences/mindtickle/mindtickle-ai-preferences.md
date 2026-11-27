---
api_specs:
- filename: mindtickle-assethub-api-openapi.yml
  format: yaml
  label: Mindtickle Assethub API
  slug: mindtickle-assethub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindtickle/openapi/mindtickle-assethub-api-openapi.yml
- filename: mindtickle-public-api-openapi.yml
  format: yaml
  label: Mindtickle Public API
  slug: mindtickle-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindtickle/openapi/mindtickle-public-api-openapi.yml
- filename: mindtickle-reports-api-openapi.yml
  format: yaml
  label: Mindtickle Reports API
  slug: mindtickle-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindtickle/openapi/mindtickle-reports-api-openapi.yml
- filename: mindtickle-services-api-openapi.yml
  format: yaml
  label: Mindtickle Services API
  slug: mindtickle-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindtickle/openapi/mindtickle-services-api-openapi.yml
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
    text: Mindtickle AI Terms located at https://www.mindtickle.com/ai-terms/ shall apply to the Customer’s access and use of any AI Feature(s), provided to the Customer.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.mindtickle.com/llms.txt
    x-probed: https://www.mindtickle.com
  train_ai:
    stance: conditional
    text: Customer hereby grants Mindtickle the right to use the Customer Data solely as necessary to provide or to assist Customer in the use of the Services hereunder.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mindtickle
provenance_date: '2026-11-10'
provider_name: Mindtickle
provider_slug: mindtickle
slug: mindtickle-ai-preferences
source_date: '2026-11-10'
source_filename: mindtickle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mindtickle.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mindtickle\naid: mindtickle\nurl: https://www.mindtickle.com/legal/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer hereby grants Mindtickle the right to use the Customer Data solely as necessary to provide or to\n    assist Customer in the use of the Services hereunder.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Mindtickle AI Terms located at https://www.mindtickle.com/ai-terms/ shall apply to the Customer’s access\n    and use of any AI Feature(s), provided to the Customer.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.mindtickle.com/llms.txt\n  x-probed: https://www.mindtickle.com\n"
source_yaml_url: https://artifacts.apis.io/mindtickle/ai-preferences/mindtickle-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Mindtickle's own page on 2026-11-10.
synthetic: false
tags:
- Sales Enablement
- Revenue Productivity
- Sales Readiness
- Coaching
- Conversation Intelligence
- LMS
- Content Management
- Call AI
- Revenue Intelligence
---
