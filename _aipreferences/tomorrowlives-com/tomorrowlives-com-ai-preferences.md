---
api_specs:
- filename: tomorrowlives-com-account-api-openapi.yml
  format: yaml
  label: tomorrowlives-com Account API
  slug: tomorrowlives-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomorrowlives-com/openapi/tomorrowlives-com-account-api-openapi.yml
- filename: tomorrowlives-com-jobs-api-openapi.yml
  format: yaml
  label: tomorrowlives-com Jobs API
  slug: tomorrowlives-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomorrowlives-com/openapi/tomorrowlives-com-jobs-api-openapi.yml
- filename: tomorrowlives-com-lab-api-openapi.yml
  format: yaml
  label: tomorrowlives-com Lab API
  slug: tomorrowlives-com-lab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomorrowlives-com/openapi/tomorrowlives-com-lab-api-openapi.yml
- filename: tomorrowlives-com-mcp-api-openapi.yml
  format: yaml
  label: tomorrowlives-com MCP API
  slug: tomorrowlives-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomorrowlives-com/openapi/tomorrowlives-com-mcp-api-openapi.yml
- filename: tomorrowlives-com-production-engines-api-openapi.yml
  format: yaml
  label: tomorrowlives-com Production engines API
  slug: tomorrowlives-com-production-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomorrowlives-com/openapi/tomorrowlives-com-production-engines-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We may also apply a soft guard against abnormal or automated use to keep the service stable.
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
    content_signals: true
    llms_txt_url: https://tomorrowlives.com/llms.txt
    x-probed: https://tomorrowlives.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: tomorrowlives-com
provenance_date: '2026-11-10'
provider_name: tomorrowlives-com
provider_slug: tomorrowlives-com
slug: tomorrowlives-com-ai-preferences
source_date: '2026-11-10'
source_filename: tomorrowlives-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tomorrowlives.com/account/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: tomorrowlives-com\naid: tomorrowlives-com\nurl: https://tomorrowlives.com/account/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We may also apply a soft guard against abnormal or automated use to keep the service stable.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://tomorrowlives.com/llms.txt\n\
  \  x-probed: https://tomorrowlives.com\n"
source_yaml_url: https://artifacts.apis.io/tomorrowlives-com/ai-preferences/tomorrowlives-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from tomorrowlives-com's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Generative
- Engines
- Creative
---
