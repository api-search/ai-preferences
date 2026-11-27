---
api_specs:
- filename: columbia-sportswear-externalimage-api-openapi.yml
  format: yaml
  label: Columbia Sportswear External Image API
  slug: columbia-sportswear-externalimage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/columbia-sportswear/openapi/columbia-sportswear-externalimage-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, crawler, scraper or other automated means or interface not provided by us to access the Sites and/or Interactive Areas or to extract data;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Columbia may use artificial intelligence tools to generate summaries or highlights of product reviews or other content on the Sites.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.columbia.com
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
name: Columbia Sportswear
provenance_date: '2026-11-09'
provider_name: Columbia Sportswear
provider_slug: columbia-sportswear
slug: columbia-sportswear-ai-preferences
source_date: '2026-11-09'
source_filename: columbia-sportswear-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.columbia.com/t/legal/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Columbia Sportswear\naid: columbia-sportswear\nurl: https://www.columbia.com/t/legal/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Columbia may use artificial intelligence tools to generate summaries or highlights of product reviews or\n    other content on the Sites.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, crawler, scraper or other automated means or interface not provided by us to access\n    the Sites\
  \ and/or Interactive Areas or to extract data;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.columbia.com\n"
source_yaml_url: https://artifacts.apis.io/columbia-sportswear/ai-preferences/columbia-sportswear-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Columbia Sportswear's own page on 2026-11-09.
synthetic: false
tags:
- Apparel
- B2B
- Consumer Management
- Content Management
- Digital Asset Management
- Footwear
- Fortune 1000
- Outdoor
- Partner API
- Product Imagery
- Retail
- Fashion
---
