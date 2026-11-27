---
api_specs:
- filename: influitive-events-api-openapi.yml
  format: yaml
  label: Influitive Events API
  slug: influitive-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influitive/openapi/influitive-events-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access (or attempt to access) any of the Services by any means (including automated means) other than through the User ID that is provided by Influitive;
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
    x-probed: https://influitive.com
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
name: Influitive
provenance_date: '2026-11-09'
provider_name: Influitive
provider_slug: influitive
slug: influitive-ai-preferences
source_date: '2026-11-09'
source_filename: influitive-ai-preferences.yml
source_heading: AI Preferences
source_page: https://influitive.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Influitive\naid: influitive\nurl: https://influitive.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access (or attempt to access) any of the Services by any means (including automated means) other than through\n    the User ID that is provided by Influitive;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://influitive.com\n"
source_yaml_url: https://artifacts.apis.io/influitive/ai-preferences/influitive-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Influitive's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Customer Advocacy
- Customer Community
- Customer Engagement
- Advocacy Marketing
- Referral Marketing
- Customer Loyalty
- Gamification
- Webhook
- Software-as-a-Service
---
