---
api_specs:
- filename: fetchlayer-openapi-generated.yml
  format: yaml
  label: FetchLayer API
  slug: fetchlayer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/_ae-authored/fetchlayer-openapi-generated.yml
- filename: fetchlayer-airbnb-api-openapi.yml
  format: yaml
  label: HootCodes Airbnb API
  slug: fetchlayer-airbnb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-airbnb-api-openapi.yml
- filename: fetchlayer-bing-api-openapi.yml
  format: yaml
  label: HootCodes Bing API
  slug: fetchlayer-bing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-bing-api-openapi.yml
- filename: fetchlayer-douyin-api-openapi.yml
  format: yaml
  label: HootCodes Douyin API
  slug: fetchlayer-douyin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-douyin-api-openapi.yml
- filename: fetchlayer-duckduckgo-api-openapi.yml
  format: yaml
  label: HootCodes Duckduckgo API
  slug: fetchlayer-duckduckgo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-duckduckgo-api-openapi.yml
- filename: fetchlayer-ebay-api-openapi.yml
  format: yaml
  label: HootCodes eBay API
  slug: fetchlayer-ebay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-ebay-api-openapi.yml
- filename: fetchlayer-temu-api-openapi.yml
  format: yaml
  label: HootCodes Temu API
  slug: fetchlayer-temu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-temu-api-openapi.yml
- filename: fetchlayer-weibo-api-openapi.yml
  format: yaml
  label: HootCodes Weibo API
  slug: fetchlayer-weibo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchlayer/openapi/fetchlayer-weibo-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: enabling AI IDEs and agents to call our endpoints programmatically
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: if you pipe FetchLayer output into large language models, retrieval-augmented generation (RAG) systems, fine-tuning pipelines, or any other AI/ML workflow, you are independently responsible for ensuring that your AI utilization complies with applicable copyright law, platform terms, and data protection regulations.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://fetchlayer.dev/llms.txt
    x-probed: https://fetchlayer.dev
  train_ai:
    stance: prohibited
    text: HootCodes LTD does not train models on the data that passes through the service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: HootCodes
provenance_date: '2026-11-09'
provider_name: HootCodes
provider_slug: fetchlayer
slug: fetchlayer-ai-preferences
source_date: '2026-11-09'
source_filename: fetchlayer-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fetchlayer.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HootCodes\naid: fetchlayer\nurl: https://fetchlayer.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: HootCodes LTD does not train models on the data that passes through the service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: if you pipe FetchLayer output into large language models, retrieval-augmented generation (RAG) systems,\n    fine-tuning pipelines, or any other AI/ML workflow, you are independently responsible for ensuring that your\n    AI utilization complies with applicable copyright law, platform terms, and data protection\
  \ regulations.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: enabling AI IDEs and agents to call our endpoints programmatically\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://fetchlayer.dev/llms.txt\n  x-probed: https://fetchlayer.dev\n"
source_yaml_url: https://artifacts.apis.io/fetchlayer/ai-preferences/fetchlayer-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from HootCodes's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Social Media
- Data Extraction
- Software-as-a-Service
---
