---
api_specs:
- filename: lucent-insights-api-openapi.yml
  format: yaml
  label: Lucent Insights API
  slug: lucent-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucent/openapi/lucent-insights-api-openapi.yml
- filename: lucent-issues-api-openapi.yml
  format: yaml
  label: Lucent Issues API
  slug: lucent-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucent/openapi/lucent-issues-api-openapi.yml
- filename: lucent-sdk-api-openapi.yml
  format: yaml
  label: Lucent Sdk API
  slug: lucent-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucent/openapi/lucent-sdk-api-openapi.yml
- filename: lucent-signals-api-openapi.yml
  format: yaml
  label: Lucent Signals API
  slug: lucent-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucent/openapi/lucent-signals-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated system, including without limitation "robots," "spiders," "offline readers," etc., to access the Services in a manner that sends more request messages to the servers hosting the Services than a human can reasonably produce in the same period of time by using a conventional on-line web browser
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
    llms_txt_url: https://lucenthq.com/llms.txt
    x-probed: https://lucenthq.com
  train_ai:
    stance: prohibited
    text: You (x) shall not represent that Output was human-generated or use the Output to train your own machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lucent
provenance_date: '2026-11-09'
provider_name: Lucent
provider_slug: lucent
slug: lucent-ai-preferences
source_date: '2026-11-09'
source_filename: lucent-ai-preferences.yml
source_heading: AI Preferences
source_page: https://lucenthq.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lucent\naid: lucent\nurl: https://lucenthq.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You (x) shall not represent that Output was human-generated or use the Output to train your own machine\n    learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automated system, including without limitation \"robots,\" \"spiders,\" \"offline readers,\" etc., to\n    access the Services in a manner that sends more request messages\
  \ to the servers hosting the Services than a\n    human can reasonably produce in the same period of time by using a conventional on-line web browser\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://lucenthq.com/llms.txt\n  x-probed: https://lucenthq.com\n"
source_yaml_url: https://artifacts.apis.io/lucent/ai-preferences/lucent-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Lucent's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Session Replay
- Product Analytics
- Bug Detection
- Observability
- Artificial Intelligence
- Developer Tools
- MCP
- Webhook
---
