---
api_specs:
- filename: thread-page-endpoint-urls-api-openapi.yml
  format: yaml
  label: ThreadPage Endpoint URLs API
  slug: thread-page-endpoint-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thread-page/openapi/thread-page-endpoint-urls-api-openapi.yml
- filename: thread-page-events-api-openapi.yml
  format: yaml
  label: ThreadPage Events API
  slug: thread-page-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thread-page/openapi/thread-page-events-api-openapi.yml
- filename: thread-page-integration-api-api-openapi.yml
  format: yaml
  label: ThreadPage Integration API
  slug: thread-page-integration-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thread-page/openapi/thread-page-integration-api-api-openapi.yml
- filename: thread-page-requests-api-openapi.yml
  format: yaml
  label: ThreadPage Requests API
  slug: thread-page-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thread-page/openapi/thread-page-requests-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Access ThreadPage by automated means through the connections, exports and interfaces we provide for that purpose, and do not use other automated access in a way that circumvents limits or places an unreasonable load on the service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'By default it uses Included AI , the AI that Pro includes: a model that our AI provider runs for us, as the Privacy Policy describes; you can choose your own model key, @Claude or @GPT, instead.'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://thread.page/llms.txt
    x-probed: https://thread.page
  train_ai:
    stance: prohibited
    text: It does not let us sell your Notes, publish them for our own purposes or use Note content, including content in shared places, to train general-purpose AI models.
  train_genai:
    stance: prohibited
    text: It does not let us sell your Notes, publish them for our own purposes or use Note content, including content in shared places, to train general-purpose AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ThreadPage
provenance_date: '2026-11-10'
provider_name: ThreadPage
provider_slug: thread-page
slug: thread-page-ai-preferences
source_date: '2026-11-10'
source_filename: thread-page-ai-preferences.yml
source_heading: AI Preferences
source_page: https://thread.page/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ThreadPage\naid: thread-page\nurl: https://thread.page/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: It does not let us sell your Notes, publish them for our own purposes or use Note content, including content\n    in shared places, to train general-purpose AI models.\ntrain_genai:\n  stance: prohibited\n  text: It does not let us sell your Notes, publish them for our own purposes or use Note content, including content\n    in shared places, to train general-purpose AI models.\nai_use:\n  stance: conditional\n  text: 'By default it uses Included AI , the AI that\
  \ Pro includes: a model that our AI provider runs for us, as\n    the Privacy Policy describes; you can choose your own model key, @Claude or @GPT, instead.'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Access ThreadPage by automated means through the connections, exports and interfaces we provide for that\n    purpose, and do not use other automated access in a way that circumvents limits or places an unreasonable load\n    on the service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://thread.page/llms.txt\n  x-probed: https://thread.page\n"
source_yaml_url: https://artifacts.apis.io/thread-page/ai-preferences/thread-page-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from ThreadPage's own page on 2026-11-10.
synthetic: false
tags:
- Notes
- Collaboration
- Productivity
- Artificial Intelligence
- Web App
---
