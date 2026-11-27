---
api_specs:
- filename: curated-for-you-companies-api-openapi.yml
  format: yaml
  label: Curated for You Companies API
  slug: curated-for-you-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curated-for-you/openapi/curated-for-you-companies-api-openapi.yml
- filename: curated-for-you-curations-api-openapi.yml
  format: yaml
  label: Curated for You Curations API
  slug: curated-for-you-curations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curated-for-you/openapi/curated-for-you-curations-api-openapi.yml
- filename: curated-for-you-users-api-openapi.yml
  format: yaml
  label: Curated for You Users API
  slug: curated-for-you-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curated-for-you/openapi/curated-for-you-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access, retrieve any data from, or otherwise perform any other activities on or through the Application using any type of software or other automated process (e.g., scripts, robots, scrapers, crawlers, or spiders);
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
    x-probed: https://curatedforyou.io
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
name: Curated for You
provenance_date: '2026-11-09'
provider_name: Curated for You
provider_slug: curated-for-you
slug: curated-for-you-ai-preferences
source_date: '2026-11-09'
source_filename: curated-for-you-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.curatedforyou.io/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Curated for You\naid: curated-for-you\nurl: https://www.curatedforyou.io/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access, retrieve any data from, or otherwise perform any other activities on or through the Application\n    using any type of software or other automated process (e.g., scripts, robots, scrapers, crawlers, or spiders);\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://curatedforyou.io\n"
source_yaml_url: https://artifacts.apis.io/curated-for-you/ai-preferences/curated-for-you-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Curated for You's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Commerce
- Retail
- Product Discovery
- Personalization
- Artificial Intelligence
- Curation
- Shopify
- Lifestyle Commerce
---
