---
api_specs:
- filename: revinate-hotel-sets-api-openapi.yml
  format: yaml
  label: Revinate Hotel Sets API
  slug: revinate-hotel-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revinate/openapi/revinate-hotel-sets-api-openapi.yml
- filename: revinate-hotels-api-openapi.yml
  format: yaml
  label: Revinate Hotels API
  slug: revinate-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revinate/openapi/revinate-hotels-api-openapi.yml
- filename: revinate-languages-api-openapi.yml
  format: yaml
  label: Revinate Languages API
  slug: revinate-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revinate/openapi/revinate-languages-api-openapi.yml
- filename: revinate-review-sites-api-openapi.yml
  format: yaml
  label: Revinate Review Sites API
  slug: revinate-review-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revinate/openapi/revinate-review-sites-api-openapi.yml
- filename: revinate-reviews-api-openapi.yml
  format: yaml
  label: Revinate Reviews API
  slug: revinate-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revinate/openapi/revinate-reviews-api-openapi.yml
- filename: revinate-widget-reviews-api-openapi.yml
  format: yaml
  label: Revinate Widget Reviews API
  slug: revinate-widget-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revinate/openapi/revinate-widget-reviews-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: You must not use the website to create an account through unauthorized means, including but not limited to, by using an automated device, script, bot, spider, crawler or scraper.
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
    x-probed: https://www.revinate.com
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
name: Revinate
provenance_date: '2026-11-10'
provider_name: Revinate
provider_slug: revinate
slug: revinate-ai-preferences
source_date: '2026-11-10'
source_filename: revinate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.revinate.com/website-terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Revinate\naid: revinate\nurl: https://www.revinate.com/website-terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You must not use the website to create an account through unauthorized means, including but not limited\n    to, by using an automated device, script, bot, spider, crawler or scraper.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.revinate.com\n"
source_yaml_url: https://artifacts.apis.io/revinate/ai-preferences/revinate-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Revinate's own page on 2026-11-10.
synthetic: false
tags:
- Hospitality
- Hotels
- Reviews
- Reputation Management
- Guest Data Platform
- CRM
- Sentiment Analysis
- Travel
- Marketing
- Customer Feedback
---
