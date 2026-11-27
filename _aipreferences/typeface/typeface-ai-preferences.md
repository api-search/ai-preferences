---
api_specs:
- filename: typeface-audiences-api-openapi.yml
  format: yaml
  label: Typeface Audiences API
  slug: typeface-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-audiences-api-openapi.yml
- filename: typeface-authentication-api-openapi.yml
  format: yaml
  label: Typeface Authentication API
  slug: typeface-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-authentication-api-openapi.yml
- filename: typeface-basic-services-api-openapi.yml
  format: yaml
  label: Typeface Basic Services API
  slug: typeface-basic-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-basic-services-api-openapi.yml
- filename: typeface-brand-kits-api-openapi.yml
  format: yaml
  label: Typeface Brand Kits API
  slug: typeface-brand-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-brand-kits-api-openapi.yml
- filename: typeface-content-generation-api-openapi.yml
  format: yaml
  label: Typeface Content Generation API
  slug: typeface-content-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-content-generation-api-openapi.yml
- filename: typeface-content-service-api-openapi.yml
  format: yaml
  label: Typeface Content Service API
  slug: typeface-content-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-content-service-api-openapi.yml
- filename: typeface-digital-assets-api-openapi.yml
  format: yaml
  label: Typeface Digital Assets API
  slug: typeface-digital-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-digital-assets-api-openapi.yml
- filename: typeface-discovery-api-openapi.yml
  format: yaml
  label: Typeface Discovery API
  slug: typeface-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-discovery-api-openapi.yml
- filename: typeface-feeds-api-openapi.yml
  format: yaml
  label: Typeface Feeds API
  slug: typeface-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-feeds-api-openapi.yml
- filename: typeface-profile-service-api-openapi.yml
  format: yaml
  label: Typeface Profile Service API
  slug: typeface-profile-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-profile-service-api-openapi.yml
- filename: typeface-projects-api-openapi.yml
  format: yaml
  label: Typeface Projects API
  slug: typeface-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-projects-api-openapi.yml
- filename: typeface-provisioning-api-openapi.yml
  format: yaml
  label: Typeface Provisioning API
  slug: typeface-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-provisioning-api-openapi.yml
- filename: typeface-provisioning-service-api-openapi.yml
  format: yaml
  label: Typeface Provisioning Service API
  slug: typeface-provisioning-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-provisioning-service-api-openapi.yml
- filename: typeface-search-service-api-openapi.yml
  format: yaml
  label: Typeface Search Service API
  slug: typeface-search-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-search-service-api-openapi.yml
- filename: typeface-tag-library-api-openapi.yml
  format: yaml
  label: Typeface Tag Library API
  slug: typeface-tag-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeface/openapi/typeface-tag-library-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, data mining tool, data gathering or extraction tool, or any other automated means, to access, collect, copy or record our Service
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
    x-probed: https://www.typeface.ai
  train_ai:
    stance: prohibited
    text: disassemble, reverse engineer, decode or decompile any part of our Service for any purpose, including as a means to train a machine learning program or algorithmic model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Typeface
provenance_date: '2026-11-10'
provider_name: Typeface
provider_slug: typeface
slug: typeface-ai-preferences
source_date: '2026-11-10'
source_filename: typeface-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.typeface.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Typeface\naid: typeface\nurl: https://www.typeface.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: disassemble, reverse engineer, decode or decompile any part of our Service for any purpose, including as\n    a means to train a machine learning program or algorithmic model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, data mining tool, data gathering or extraction tool, or any other automated\n\
  \    means, to access, collect, copy or record our Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.typeface.ai\n"
source_yaml_url: https://artifacts.apis.io/typeface/ai-preferences/typeface-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Typeface's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Content Generation
- Marketing
- Agents
- Generative AI
- Brand Management
- Enterprise
---
