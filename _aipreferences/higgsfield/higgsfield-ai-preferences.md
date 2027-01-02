---
api_specs:
- filename: higgsfield-kling-video-api-openapi.yml
  format: yaml
  label: Higgsfield Kling Video API
  slug: higgsfield-kling-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/higgsfield/openapi/higgsfield-kling-video-api-openapi.yml
- filename: higgsfield-minimax-api-openapi.yml
  format: yaml
  label: Higgsfield Minimax API
  slug: higgsfield-minimax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/higgsfield/openapi/higgsfield-minimax-api-openapi.yml
- filename: higgsfield-requests-api-openapi.yml
  format: yaml
  label: Higgsfield Requests API
  slug: higgsfield-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/higgsfield/openapi/higgsfield-requests-api-openapi.yml
- filename: higgsfield-soul-api-openapi.yml
  format: yaml
  label: Higgsfield Soul API
  slug: higgsfield-soul-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/higgsfield/openapi/higgsfield-soul-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to “scrape” or download data from any web pages contained in the Service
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
    llms_txt_url: https://higgsfield.ai/llms.txt
    x-probed: https://higgsfield.ai
  train_ai:
    stance: allowed
    text: Your Content, Inputs, and Outputs may be used by Company to train, develop, enhance, evolve, and improve its (and its affiliates’) AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Higgsfield
provenance_date: '2026-11-09'
provider_name: Higgsfield AI
provider_slug: higgsfield
slug: higgsfield-ai-preferences
source_date: '2026-11-09'
source_filename: higgsfield-ai-preferences.yml
source_heading: AI Preferences
source_page: https://higgsfield.ai/terms-of-use-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Higgsfield\naid: higgsfield\nurl: https://higgsfield.ai/terms-of-use-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: Your Content, Inputs, and Outputs may be used by Company to train, develop, enhance, evolve, and improve\n    its (and its affiliates’) AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to “scrape” or download data from any web pages contained in the Service\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://higgsfield.ai/llms.txt\n  x-probed: https://higgsfield.ai\n"
source_yaml_url: https://artifacts.apis.io/higgsfield/ai-preferences/higgsfield-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Higgsfield's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Generative AI
- Video Generation
- Image Generation
- Machine Learning
- Media
- Content Creation
- Developer API
---
