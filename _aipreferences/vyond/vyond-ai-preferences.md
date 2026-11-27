---
api_specs:
- filename: vyond-content-generation-api-openapi.yml
  format: yaml
  label: Vyond Content Generation API
  slug: vyond-content-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vyond/openapi/vyond-content-generation-api-openapi.yml
- filename: vyond-parameter-api-openapi.yml
  format: yaml
  label: Vyond Parameter API
  slug: vyond-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vyond/openapi/vyond-parameter-api-openapi.yml
- filename: vyond-scim-api-openapi.yml
  format: yaml
  label: Vyond SCIM API
  slug: vyond-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vyond/openapi/vyond-scim-api-openapi.yml
- filename: vyond-turbo-api-openapi.yml
  format: yaml
  label: Vyond Turbo API
  slug: vyond-turbo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vyond/openapi/vyond-turbo-api-openapi.yml
- filename: vyond-user-api-openapi.yml
  format: yaml
  label: Vyond User API
  slug: vyond-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vyond/openapi/vyond-user-api-openapi.yml
- filename: vyond-video-api-openapi.yml
  format: yaml
  label: Vyond Video API
  slug: vyond-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vyond/openapi/vyond-video-api-openapi.yml
- filename: vyond-video-export-api-openapi.yml
  format: yaml
  label: Vyond Video Export API
  slug: vyond-video-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vyond/openapi/vyond-video-export-api-openapi.yml
- filename: vyond-webhook-api-openapi.yml
  format: yaml
  label: Vyond Webhook API
  slug: vyond-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vyond/openapi/vyond-webhook-api-openapi.yml
claim_count: 3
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
    text: Vyond AI which includes certain AI Features that enables Customer to generate Videos as further described in the Documentation.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.vyond.com/llms.txt
    x-probed: https://www.vyond.com
  train_ai:
    stance: prohibited
    text: Company will not itself use (nor will permit its third-party AI model providers and Subprocessors the right to use) Customer Content or Customer-Owned Output to create new products or services or to train any large language AI models or machine learning algorithms.
  train_genai:
    stance: prohibited
    text: Company will not itself use (nor will permit its third-party AI model providers and Subprocessors the right to use) Customer Content or Customer-Owned Output to create new products or services or to train any large language AI models or machine learning algorithms.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vyond
provenance_date: '2026-11-10'
provider_name: Vyond
provider_slug: vyond
slug: vyond-ai-preferences
source_date: '2026-11-10'
source_filename: vyond-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vyond.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vyond\naid: vyond\nurl: https://www.vyond.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Company will not itself use (nor will permit its third-party AI model providers and Subprocessors the right\n    to use) Customer Content or Customer-Owned Output to create new products or services or to train any large language\n    AI models or machine learning algorithms.\ntrain_genai:\n  stance: prohibited\n  text: Company will not itself use (nor will permit its third-party AI model providers and Subprocessors the right\n    to use) Customer Content or Customer-Owned Output to create\
  \ new products or services or to train any large language\n    AI models or machine learning algorithms.\nai_use:\n  stance: allowed\n  text: Vyond AI which includes certain AI Features that enables Customer to generate Videos as further described\n    in the Documentation.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.vyond.com/llms.txt\n  x-probed: https://www.vyond.com\n"
source_yaml_url: https://artifacts.apis.io/vyond/ai-preferences/vyond-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Vyond's own page on 2026-11-10.
synthetic: false
tags:
- Video
- Animation
- Video Generation
- Artificial Intelligence
- E-Learning
- Learning and Development
- Content Generation
- SCIM
- Identity Provisioning
- Webhook
- Enterprise
- Media
---
