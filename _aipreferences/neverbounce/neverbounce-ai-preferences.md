---
api_specs:
- filename: neverbounce-account-api-openapi.yml
  format: yaml
  label: NeverBounce Account API
  slug: neverbounce-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverbounce/openapi/neverbounce-account-api-openapi.yml
- filename: neverbounce-jobs-api-openapi.yml
  format: yaml
  label: NeverBounce Jobs API
  slug: neverbounce-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverbounce/openapi/neverbounce-jobs-api-openapi.yml
- filename: neverbounce-single-api-openapi.yml
  format: yaml
  label: NeverBounce Single API
  slug: neverbounce-single-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverbounce/openapi/neverbounce-single-api-openapi.yml
- filename: neverbounce-poe-api-openapi.yml
  format: yaml
  label: NeverBounce POE API
  slug: neverbounce-poe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverbounce/openapi/neverbounce-poe-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or use automated means to extract data from the Site;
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
    x-probed: https://www.neverbounce.com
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
name: NeverBounce
provenance_date: '2026-11-10'
provider_name: NeverBounce
provider_slug: neverbounce
slug: neverbounce-ai-preferences
source_date: '2026-11-10'
source_filename: neverbounce-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.neverbounce.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NeverBounce\naid: neverbounce\nurl: https://www.neverbounce.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or use automated means to extract data from the Site;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.neverbounce.com\n"
source_yaml_url: https://artifacts.apis.io/neverbounce/ai-preferences/neverbounce-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from NeverBounce's own page on 2026-11-10.
synthetic: false
tags:
- Email Verification
- Email Hygiene
- Deliverability
- Marketing
- List Cleaning
- Data Quality
- ZoomInfo
- Email
---
