---
api_specs:
- filename: microsoft-edge-browser-api-openapi.yml
  format: yaml
  label: Microsoft Edge Browser API
  slug: microsoft-edge-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-edge/openapi/microsoft-edge-browser-api-openapi.yml
- filename: microsoft-edge-packages-api-openapi.yml
  format: yaml
  label: Microsoft Edge Packages API
  slug: microsoft-edge-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-edge/openapi/microsoft-edge-packages-api-openapi.yml
- filename: microsoft-edge-pages-api-openapi.yml
  format: yaml
  label: Microsoft Edge Pages API
  slug: microsoft-edge-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-edge/openapi/microsoft-edge-pages-api-openapi.yml
- filename: microsoft-edge-products-api-openapi.yml
  format: yaml
  label: Microsoft Edge Products API
  slug: microsoft-edge-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-edge/openapi/microsoft-edge-products-api-openapi.yml
- filename: microsoft-edge-publishing-api-openapi.yml
  format: yaml
  label: Microsoft Edge Publishing API
  slug: microsoft-edge-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-edge/openapi/microsoft-edge-publishing-api-openapi.yml
- filename: microsoft-edge-targets-api-openapi.yml
  format: yaml
  label: Microsoft Edge Targets API
  slug: microsoft-edge-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-edge/openapi/microsoft-edge-targets-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI services.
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
    x-probed: https://www.microsoft.com
  train_ai:
    stance: prohibited
    text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or indirectly) any other AI service.
  train_genai:
    stance: prohibited
    text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or indirectly) any other AI service.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Microsoft Edge
provenance_date: '2026-11-10'
provider_name: Microsoft Edge
provider_slug: microsoft-edge
slug: microsoft-edge-ai-preferences
source_date: '2026-11-10'
source_filename: microsoft-edge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Microsoft Edge\naid: microsoft-edge\nurl: https://www.microsoft.com/en-us/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\ntrain_genai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI\n    services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/microsoft-edge/ai-preferences/microsoft-edge-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Microsoft Edge's own page on 2026-11-10.
synthetic: false
tags:
- Browser
- Chromium
- Developer Tools
- Edge
- Extensions
- Microsoft
- Progressive Web Apps
- Web Development
- Webview
---
