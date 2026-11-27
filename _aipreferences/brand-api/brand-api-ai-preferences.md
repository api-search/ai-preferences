---
api_specs:
- filename: brand-api-brands-api-openapi.yml
  format: yaml
  label: Brand API (Brandfetch) Brands API
  slug: brand-api-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brand-api/openapi/brand-api-brands-api-openapi.yml
- filename: brand-api-context-api-openapi.yml
  format: yaml
  label: Brand API (Brandfetch) Context API
  slug: brand-api-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brand-api/openapi/brand-api-context-api-openapi.yml
- filename: brand-api-search-api-openapi.yml
  format: yaml
  label: Brand API (Brandfetch) Search API
  slug: brand-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brand-api/openapi/brand-api-search-api-openapi.yml
- filename: brand-api-viewer-api-openapi.yml
  format: yaml
  label: Brand API (Brandfetch) Viewer API
  slug: brand-api-viewer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brand-api/openapi/brand-api-viewer-api-openapi.yml
- filename: brand-api-agents-api-openapi.yml
  format: yaml
  label: Brand API (Brandfetch) Agents API
  slug: brand-api-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brand-api/openapi/brand-api-agents-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: crawl or scrape, whether manually or by automated means (including bots, scrapers, and spiders), to view, access, or collect information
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
    content_signals: true
    llms_txt_url: https://brandfetch.com/llms.txt
    x-probed: https://www.brandfetch.com
  train_ai:
    stance: prohibited
    text: Training any form of generative or machine-learning artificial intelligence, including but not limited to language models or other AI systems, using data obtained through the use of the Services is strictly forbidden unless a prior written agreement is in place.
  train_genai:
    stance: prohibited
    text: Training any form of generative or machine-learning artificial intelligence, including but not limited to language models or other AI systems, using data obtained through the use of the Services is strictly forbidden unless a prior written agreement is in place.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Brand API (Brandfetch)
provenance_date: '2026-11-09'
provider_name: Brand API (Brandfetch)
provider_slug: brand-api
slug: brand-api-ai-preferences
source_date: '2026-11-09'
source_filename: brand-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://brandfetch.com/terms?mode=dev
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brand API (Brandfetch)\naid: brand-api\nurl: https://brandfetch.com/terms?mode=dev\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Training any form of generative or machine-learning artificial intelligence, including but not limited to\n    language models or other AI systems, using data obtained through the use of the Services is strictly forbidden\n    unless a prior written agreement is in place.\ntrain_genai:\n  stance: prohibited\n  text: Training any form of generative or machine-learning artificial intelligence, including but not limited to\n    language models or other AI systems,\
  \ using data obtained through the use of the Services is strictly forbidden\n    unless a prior written agreement is in place.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: crawl or scrape, whether manually or by automated means (including bots, scrapers, and spiders), to view,\n    access, or collect information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://brandfetch.com/llms.txt\n  x-probed: https://www.brandfetch.com\n"
source_yaml_url: https://artifacts.apis.io/brand-api/ai-preferences/brand-api-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Brand API (Brandfetch)'s own page on 2026-11-09.
synthetic: false
tags:
- Brands
- Logo
- Brand Assets
- Company Data
- Firmographics
- Brand Context
- Merchant Enrichment
- Agent Tools
- A2A
---
