---
api_specs:
- filename: prorataai-chat-api-openapi.yml
  format: yaml
  label: ProRata.ai Chat API
  slug: prorataai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-chat-api-openapi.yml
- filename: prorataai-health-api-openapi.yml
  format: yaml
  label: ProRata.ai Health API
  slug: prorataai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-health-api-openapi.yml
- filename: prorataai-publishers-api-openapi.yml
  format: yaml
  label: ProRata.ai Publishers API
  slug: prorataai-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-publishers-api-openapi.yml
- filename: prorataai-questions-api-openapi.yml
  format: yaml
  label: ProRata.ai Questions API
  slug: prorataai-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-questions-api-openapi.yml
- filename: prorataai-root-api-openapi.yml
  format: yaml
  label: ProRata.ai Root API
  slug: prorataai-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-root-api-openapi.yml
- filename: prorataai-summaries-api-openapi.yml
  format: yaml
  label: ProRata.ai Summaries API
  slug: prorataai-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-summaries-api-openapi.yml
- filename: prorataai-threads-api-openapi.yml
  format: yaml
  label: ProRata.ai Threads API
  slug: prorataai-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-threads-api-openapi.yml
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
    llms_txt_url: https://prorata.ai/llms.txt
    x-probed: https://prorata.ai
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
name: ProRata.ai
provenance_date: '2026-11-10'
provider_name: ProRata.ai
provider_slug: prorataai
slug: prorataai-ai-preferences
source_date: '2026-11-10'
source_filename: prorataai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gist.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ProRata.ai\naid: prorataai\nurl: https://gist.ai/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Output (or any other part of the Services) to train any other artificial intelligence products or\n    services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access (or attempt to access) the Services or any Content therein through any automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://prorata.ai/llms.txt\n  x-probed: https://prorata.ai\n"
source_yaml_url: https://artifacts.apis.io/prorataai/ai-preferences/prorataai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ProRata.ai's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Search
- Content
- Publishing
- Advertising
- Attribution
- Answer Engines
- Generative AI
- Media
- Content Licensing
---
