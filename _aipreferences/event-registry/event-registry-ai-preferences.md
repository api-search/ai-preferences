---
api_specs:
- filename: event-registry-articles-api-openapi.yml
  format: yaml
  label: Event Registry Articles API
  slug: event-registry-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/event-registry/openapi/event-registry-articles-api-openapi.yml
- filename: event-registry-events-api-openapi.yml
  format: yaml
  label: Event Registry Events API
  slug: event-registry-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/event-registry/openapi/event-registry-events-api-openapi.yml
- filename: event-registry-suggest-api-openapi.yml
  format: yaml
  label: Event Registry Suggest API
  slug: event-registry-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/event-registry/openapi/event-registry-suggest-api-openapi.yml
- filename: event-registry-topic-pages-api-openapi.yml
  format: yaml
  label: Event Registry Topic Pages API
  slug: event-registry-topic-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/event-registry/openapi/event-registry-topic-pages-api-openapi.yml
- filename: event-registry-usage-api-openapi.yml
  format: yaml
  label: Event Registry Usage API
  slug: event-registry-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/event-registry/openapi/event-registry-usage-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Process the content with your own software and AI/LLM systems, including third-party AI providers acting on your behalf, as long as they don’t keep it to train their models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://eventregistry.org/llms.txt
    x-probed: https://eventregistry.org
  train_ai:
    stance: prohibited
    text: Process the data with your own software and with artificial intelligence systems, including third-party providers that process the data on your behalf, provided that such providers do not retain the data to train their own models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Event Registry
provenance_date: '2026-11-09'
provider_name: Event Registry
provider_slug: event-registry
slug: event-registry-ai-preferences
source_date: '2026-11-09'
source_filename: event-registry-ai-preferences.yml
source_heading: AI Preferences
source_page: https://newsapi.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Event Registry\naid: event-registry\nurl: https://newsapi.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Process the data with your own software and with artificial intelligence systems, including third-party\n    providers that process the data on your behalf, provided that such providers do not retain the data to train\n    their own models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Process the content with your own software and AI/LLM systems, including third-party AI providers acting\n    on your behalf, as long as they don’t keep\
  \ it to train their models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://eventregistry.org/llms.txt\n  x-probed: https://eventregistry.org\n"
source_yaml_url: https://artifacts.apis.io/event-registry/ai-preferences/event-registry-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Event Registry's own page on 2026-11-09.
synthetic: false
tags:
- News
- Media Monitoring
- News Intelligence
- Event Detection
- Named Entity Recognition
- Sentiment Analysis
- Media Analytics
- News API
---
