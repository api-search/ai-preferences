---
api_specs:
- filename: gist-chat-api-openapi.yml
  format: yaml
  label: Gist Chat API
  slug: gist-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-chat-api-openapi.yml
- filename: gist-health-api-openapi.yml
  format: yaml
  label: Gist Health API
  slug: gist-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-health-api-openapi.yml
- filename: gist-publishers-api-openapi.yml
  format: yaml
  label: Gist Publishers API
  slug: gist-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-publishers-api-openapi.yml
- filename: gist-questions-api-openapi.yml
  format: yaml
  label: Gist Questions API
  slug: gist-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-questions-api-openapi.yml
- filename: gist-root-api-openapi.yml
  format: yaml
  label: Gist Root API
  slug: gist-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-root-api-openapi.yml
- filename: gist-summaries-api-openapi.yml
  format: yaml
  label: Gist Summaries API
  slug: gist-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-summaries-api-openapi.yml
- filename: gist-threads-api-openapi.yml
  format: yaml
  label: Gist Threads API
  slug: gist-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-threads-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access (or attempt to access) the Services or any Content therein through any automated means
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
    x-probed: https://gist.ai
  train_ai:
    stance: prohibited
    text: use the Output (or any other part of the Services) to train any other artificial intelligence products or services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gist
provenance_date: '2026-11-09'
provider_name: Gist
provider_slug: gist
slug: gist-ai-preferences
source_date: '2026-11-09'
source_filename: gist-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gist.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gist\naid: gist\nurl: https://gist.ai/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Output (or any other part of the Services) to train any other artificial intelligence products or\n    services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access (or attempt to access) the Services or any Content therein through any automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://gist.ai\n"
source_yaml_url: https://artifacts.apis.io/gist/ai-preferences/gist-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Gist's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Generative AI
- Advertising
- Marketing
- Brand Visibility
- Publishers
- Search
- Content
- Answer Engine
- Attribution
- Content Licensing
- Media
- RAG
- AdTech
---
