---
api_specs:
- filename: pexels-collections-api-openapi.yml
  format: yaml
  label: Pexels Collections API
  slug: pexels-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexels/openapi/pexels-collections-api-openapi.yml
- filename: pexels-photos-api-openapi.yml
  format: yaml
  label: Pexels Photos API
  slug: pexels-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexels/openapi/pexels-photos-api-openapi.yml
- filename: pexels-videos-api-openapi.yml
  format: yaml
  label: Pexels Videos API
  slug: pexels-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexels/openapi/pexels-videos-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: the use of programs or robots for automatic data collection and/or extraction of digital data on the Service and/or the content available therein is strictly prohibited for all unauthorised purposes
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
    x-probed: https://www.pexels.com
  train_ai:
    stance: conditional
    text: opting out of future AI training by updating your preferences in your account settings at any time.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pexels
provenance_date: '2026-11-10'
provider_name: Pexels
provider_slug: pexels
slug: pexels-ai-preferences
source_date: '2026-11-10'
source_filename: pexels-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pexels.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pexels\naid: pexels\nurl: https://www.pexels.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: opting out of future AI training by updating your preferences in your account settings at any time.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: the use of programs or robots for automatic data collection and/or extraction of digital data on the Service\n    and/or the content available therein is strictly prohibited for all unauthorised\
  \ purposes\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.pexels.com\n"
source_yaml_url: https://artifacts.apis.io/pexels/ai-preferences/pexels-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Pexels's own page on 2026-11-10.
synthetic: false
tags:
- Photos
- Stock Media
- Video
---
