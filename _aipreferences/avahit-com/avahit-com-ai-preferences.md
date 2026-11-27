---
api_specs:
- filename: avahit-com-catalog-api-openapi.yml
  format: yaml
  label: Avahit Catalog API
  slug: avahit-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avahit-com/openapi/avahit-com-catalog-api-openapi.yml
- filename: avahit-com-lookup-api-openapi.yml
  format: yaml
  label: Avahit Lookup API
  slug: avahit-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avahit-com/openapi/avahit-com-lookup-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Automated bulk posting, scraped catalogs, or content generated purely to farm clicks.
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
    llms_txt_url: https://avahit.com/llms.txt
    x-probed: https://avahit.com
  train_ai:
    stance: prohibited
    text: We do not sell your content, license it to other companies, or use it to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Avahit
provenance_date: '2026-11-09'
provider_name: Avahit
provider_slug: avahit-com
slug: avahit-com-ai-preferences
source_date: '2026-11-09'
source_filename: avahit-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://avahit.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Avahit\naid: avahit-com\nurl: https://avahit.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not sell your content, license it to other companies, or use it to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Automated bulk posting, scraped catalogs, or content generated purely to farm clicks.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://avahit.com/llms.txt\n  x-probed: https://avahit.com\n"
source_yaml_url: https://artifacts.apis.io/avahit-com/ai-preferences/avahit-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Avahit's own page on 2026-11-09.
synthetic: false
tags:
- Affiliates
- E-Commerce
- Shopping
- Amazon
- Product Discovery
---
