---
api_specs:
- filename: tapcart-development-api-block-templates-api-openapi.yml
  format: yaml
  label: Tapcart Development API - Block Templates API
  slug: tapcart-development-api-block-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapcart/openapi/tapcart-development-api-block-templates-api-openapi.yml
- filename: tapcart-development-api-blocks-api-openapi.yml
  format: yaml
  label: Tapcart Development API - Blocks API
  slug: tapcart-development-api-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapcart/openapi/tapcart-development-api-blocks-api-openapi.yml
- filename: tapcart-development-api-components-api-openapi.yml
  format: yaml
  label: Tapcart Development API - Components API
  slug: tapcart-development-api-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapcart/openapi/tapcart-development-api-components-api-openapi.yml
- filename: tapcart-development-api-dependencies-api-openapi.yml
  format: yaml
  label: Tapcart Development API - Dependencies API
  slug: tapcart-development-api-dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapcart/openapi/tapcart-development-api-dependencies-api-openapi.yml
- filename: tapcart-development-api-layouts-api-openapi.yml
  format: yaml
  label: Tapcart Development API - Layouts API
  slug: tapcart-development-api-layouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapcart/openapi/tapcart-development-api-layouts-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using manual or automated software or other means to access, “scrape,” “crawl” or “spider” any pages contained in Tapcart Properties
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Tapcart provides a chatbot that responds to user requests with automated replies, leveraging certain third party services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.tapcart.com
  train_ai:
    stance: prohibited
    text: For the avoidance of doubt, Your Content will not be used to train Tapcart’s artificial intelligence algorithms and machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tapcart
provenance_date: '2026-11-10'
provider_name: Tapcart
provider_slug: tapcart
slug: tapcart-ai-preferences
source_date: '2026-11-10'
source_filename: tapcart-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tapcart.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tapcart\naid: tapcart\nurl: https://www.tapcart.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: For the avoidance of doubt, Your Content will not be used to train Tapcart’s artificial intelligence algorithms\n    and machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Tapcart provides a chatbot that responds to user requests with automated replies, leveraging certain third\n    party services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ using manual or automated software or other means to access, “scrape,” “crawl” or “spider” any pages contained\n    in Tapcart Properties\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.tapcart.com\n"
source_yaml_url: https://artifacts.apis.io/tapcart/ai-preferences/tapcart-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Tapcart's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Mobile
- Commerce
- Shopify
- E-Commerce
- Mobile App
- Push Notifications
- Analytics
- Webhook
- Developer Tools
---
