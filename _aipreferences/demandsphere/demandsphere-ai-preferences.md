---
api_specs:
- filename: demandsphere-keywords-api-openapi.yml
  format: yaml
  label: DemandSphere Keywords API
  slug: demandsphere-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandsphere/openapi/demandsphere-keywords-api-openapi.yml
- filename: demandsphere-pages-api-openapi.yml
  format: yaml
  label: DemandSphere Pages API
  slug: demandsphere-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandsphere/openapi/demandsphere-pages-api-openapi.yml
- filename: demandsphere-searchengines-api-openapi.yml
  format: yaml
  label: DemandSphere SearchEngines API
  slug: demandsphere-searchengines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandsphere/openapi/demandsphere-searchengines-api-openapi.yml
- filename: demandsphere-sites-api-openapi.yml
  format: yaml
  label: DemandSphere Sites API
  slug: demandsphere-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandsphere/openapi/demandsphere-sites-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or launch any automated system, including, "robots," "spiders," or "offline readers," that sends more request messages to our servers in a given period of time than a human can reasonably produce
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Standard Subscription Plans license DemandSphere Data for internal marketing and product-management use only.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.demandsphere.com/llms.txt
    x-probed: https://demandsphere.com
  train_ai:
    stance: prohibited
    text: use the Services, or any data, reports, exports or other output you obtain from the Services (collectively, "DemandSphere Data"), to train, fine-tune, develop, evaluate, benchmark, ground or otherwise improve any artificial intelligence or machine learning model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DemandSphere
provenance_date: '2026-11-09'
provider_name: DemandSphere
provider_slug: demandsphere
slug: demandsphere-ai-preferences
source_date: '2026-11-09'
source_filename: demandsphere-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.demandsphere.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DemandSphere\naid: demandsphere\nurl: https://www.demandsphere.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services, or any data, reports, exports or other output you obtain from the Services (collectively,\n    \"DemandSphere Data\"), to train, fine-tune, develop, evaluate, benchmark, ground or otherwise improve any artificial\n    intelligence or machine learning model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: Standard Subscription Plans license DemandSphere Data for internal marketing and product-management\
  \ use\n    only.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or launch any automated system, including, \"robots,\" \"spiders,\" or \"offline readers,\" that sends more\n    request messages to our servers in a given period of time than a human can reasonably produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.demandsphere.com/llms.txt\n  x-probed: https://demandsphere.com\n"
source_yaml_url: https://artifacts.apis.io/demandsphere/ai-preferences/demandsphere-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from DemandSphere's own page on 2026-11-09.
synthetic: false
tags:
- Company
- SEO
- Search Intelligence
- SERP Analytics
- AI Search
- LLM Visibility
- Rank Tracking
- Analytics
- MCP
---
