---
api_specs:
- filename: microsoft-word-checkout-api-openapi.yml
  format: yaml
  label: Microsoft Word Checkout API
  slug: microsoft-word-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-checkout-api-openapi.yml
- filename: microsoft-word-comments-api-openapi.yml
  format: yaml
  label: Microsoft Word Comments API
  slug: microsoft-word-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-comments-api-openapi.yml
- filename: microsoft-word-content-api-openapi.yml
  format: yaml
  label: Microsoft Word Content API
  slug: microsoft-word-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-content-api-openapi.yml
- filename: microsoft-word-content-controls-api-openapi.yml
  format: yaml
  label: Microsoft Word Content Controls API
  slug: microsoft-word-content-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-content-controls-api-openapi.yml
- filename: microsoft-word-drive-items-api-openapi.yml
  format: yaml
  label: Microsoft Word Drive Items API
  slug: microsoft-word-drive-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-drive-items-api-openapi.yml
- filename: microsoft-word-headers-and-footers-api-openapi.yml
  format: yaml
  label: Microsoft Word Headers And Footers API
  slug: microsoft-word-headers-and-footers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-headers-and-footers-api-openapi.yml
- filename: microsoft-word-images-api-openapi.yml
  format: yaml
  label: Microsoft Word Images API
  slug: microsoft-word-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-images-api-openapi.yml
- filename: microsoft-word-permissions-api-openapi.yml
  format: yaml
  label: Microsoft Word Permissions API
  slug: microsoft-word-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-permissions-api-openapi.yml
- filename: microsoft-word-search-api-openapi.yml
  format: yaml
  label: Microsoft Word Search API
  slug: microsoft-word-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-search-api-openapi.yml
- filename: microsoft-word-sections-api-openapi.yml
  format: yaml
  label: Microsoft Word Sections API
  slug: microsoft-word-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-sections-api-openapi.yml
- filename: microsoft-word-thumbnails-api-openapi.yml
  format: yaml
  label: Microsoft Word Thumbnails API
  slug: microsoft-word-thumbnails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-thumbnails-api-openapi.yml
- filename: microsoft-word-versions-api-openapi.yml
  format: yaml
  label: Microsoft Word Versions API
  slug: microsoft-word-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-versions-api-openapi.yml
- filename: microsoft-word-body-api-openapi.yml
  format: yaml
  label: Microsoft Word Body API
  slug: microsoft-word-body-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-body-api-openapi.yml
- filename: microsoft-word-documents-api-openapi.yml
  format: yaml
  label: Microsoft Word Documents API
  slug: microsoft-word-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-documents-api-openapi.yml
- filename: microsoft-word-paragraphs-api-openapi.yml
  format: yaml
  label: Microsoft Word Paragraphs API
  slug: microsoft-word-paragraphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-paragraphs-api-openapi.yml
- filename: microsoft-word-properties-api-openapi.yml
  format: yaml
  label: Microsoft Word Properties API
  slug: microsoft-word-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-properties-api-openapi.yml
- filename: microsoft-word-styles-api-openapi.yml
  format: yaml
  label: Microsoft Word Styles API
  slug: microsoft-word-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-styles-api-openapi.yml
- filename: microsoft-word-tables-api-openapi.yml
  format: yaml
  label: Microsoft Word Tables API
  slug: microsoft-word-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-word/openapi/microsoft-word-tables-api-openapi.yml
claim_count: 2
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
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Microsoft Word
provenance_date: '2026-11-10'
provider_name: Microsoft Word
provider_slug: microsoft-word
slug: microsoft-word-ai-preferences
source_date: '2026-11-10'
source_filename: microsoft-word-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Microsoft Word\naid: microsoft-word\nurl: https://www.microsoft.com/en-us/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI\n    services.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/microsoft-word/ai-preferences/microsoft-word-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Microsoft Word's own page on 2026-11-10.
synthetic: false
tags:
- Documents
- Microsoft 365
- Office
- Productivity
- Word Processing
---
