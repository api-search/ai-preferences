---
api_specs:
- filename: openrouter-completions-api-openapi.yml
  format: yaml
  label: OpenRouter Completions API
  slug: openrouter-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouter/openapi/openrouter-completions-api-openapi.yml
- filename: openrouter-credits-api-openapi.yml
  format: yaml
  label: OpenRouter Credits API
  slug: openrouter-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouter/openapi/openrouter-credits-api-openapi.yml
- filename: openrouter-generation-api-openapi.yml
  format: yaml
  label: OpenRouter Generation API
  slug: openrouter-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouter/openapi/openrouter-generation-api-openapi.yml
- filename: openrouter-keys-api-openapi.yml
  format: yaml
  label: OpenRouter Keys API
  slug: openrouter-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouter/openapi/openrouter-keys-api-openapi.yml
- filename: openrouter-models-api-openapi.yml
  format: yaml
  label: OpenRouter Models API
  slug: openrouter-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouter/openapi/openrouter-models-api-openapi.yml
- filename: openrouter-providers-api-openapi.yml
  format: yaml
  label: OpenRouter Providers API
  slug: openrouter-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouter/openapi/openrouter-providers-api-openapi.yml
- filename: openrouter-chat-completions-api-openapi.yml
  format: yaml
  label: OpenRouter Chat Completions API
  slug: openrouter-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrouter/openapi/openrouter-chat-completions-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: develop, support or use software, devices, scripts, robots or any other means or processes (such as crawlers, browser plugins, add-ons or any other automated technology) to scrape or copy any information on the Site or the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: to use a variety of generative artificial intelligence models listed on the Site
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://openrouter.ai/llms.txt
    x-probed: https://openrouter.ai
  train_ai:
    stance: conditional
    text: Where possible, OpenRouter has opted out of model training with the Models it uses.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: OpenRouter
provenance_date: '2026-11-10'
provider_name: OpenRouter
provider_slug: openrouter
slug: openrouter-ai-preferences
source_date: '2026-11-10'
source_filename: openrouter-ai-preferences.yml
source_heading: AI Preferences
source_page: https://openrouter.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: OpenRouter\naid: openrouter\nurl: https://openrouter.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Where possible, OpenRouter has opted out of model training with the Models it uses.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: to use a variety of generative artificial intelligence models listed on the Site\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: develop, support or use software, devices, scripts, robots or any other means or processes (such as crawlers,\n    browser plugins,\
  \ add-ons or any other automated technology) to scrape or copy any information on the Site or\n    the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://openrouter.ai/llms.txt\n  x-probed: https://openrouter.ai\n"
source_yaml_url: https://artifacts.apis.io/openrouter/ai-preferences/openrouter-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from OpenRouter's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Gateways
- LLM
- Router
---
