---
api_specs:
- filename: sps-commerce-submission-api-openapi.yml
  format: yaml
  label: SPS Commerce Trading Partner Submission API
  slug: sps-commerce-trading-partner-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sps-commerce/openapi/sps-commerce-submission-api-openapi.yml
- filename: sps-commerce-inventory-api-openapi.yml
  format: yaml
  label: SPS Commerce Inventory API
  slug: sps-commerce-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sps-commerce/openapi/sps-commerce-inventory-api-openapi.yml
- filename: sps-commerce-import-api-openapi.yml
  format: yaml
  label: SPS Commerce Import API
  slug: sps-commerce-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sps-commerce/openapi/sps-commerce-import-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated tools, including robots, spiders, or crawlers, to access, retrieve, index, scrape, or data mine the Site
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
    llms_txt_url: https://www.spscommerce.com/llms.txt
    x-probed: https://www.spscommerce.com
  train_ai:
    stance: conditional
    text: For clarity, this restriction includes attempts to systematically extract, train on, or repurpose AI Feature outputs outside the intended functionality of the Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SPS Commerce
provenance_date: '2026-11-10'
provider_name: SPS Commerce
provider_slug: sps-commerce
slug: sps-commerce-ai-preferences
source_date: '2026-11-10'
source_filename: sps-commerce-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.spscommerce.com/about/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SPS Commerce\naid: sps-commerce\nurl: https://www.spscommerce.com/about/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: For clarity, this restriction includes attempts to systematically extract, train on, or repurpose AI Feature\n    outputs outside the intended functionality of the Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated tools, including robots, spiders, or crawlers, to access, retrieve, index,\
  \ scrape, or\n    data mine the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.spscommerce.com/llms.txt\n  x-probed: https://www.spscommerce.com\n"
source_yaml_url: https://artifacts.apis.io/sps-commerce/ai-preferences/sps-commerce-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from SPS Commerce's own page on 2026-11-10.
synthetic: false
tags:
- Company
- EDI
- Retail
- Supply Chain
- Commerce
- Trading Partners
- API Standards
---
