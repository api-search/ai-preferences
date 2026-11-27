---
api_specs:
- filename: qloo-com-analysis-api-openapi.yml
  format: yaml
  label: Qloo Analysis API
  slug: qloo-com-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-analysis-api-openapi.yml
- filename: qloo-com-audiences-api-openapi.yml
  format: yaml
  label: Qloo Audiences API
  slug: qloo-com-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-audiences-api-openapi.yml
- filename: qloo-com-entities-api-openapi.yml
  format: yaml
  label: Qloo Entities API
  slug: qloo-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-entities-api-openapi.yml
- filename: qloo-com-info-api-openapi.yml
  format: yaml
  label: Qloo Info API
  slug: qloo-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-info-api-openapi.yml
- filename: qloo-com-insights-api-openapi.yml
  format: yaml
  label: Qloo Insights API
  slug: qloo-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-insights-api-openapi.yml
- filename: qloo-com-search-api-openapi.yml
  format: yaml
  label: Qloo Search API
  slug: qloo-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-search-api-openapi.yml
- filename: qloo-com-tags-api-openapi.yml
  format: yaml
  label: Qloo Tags API
  slug: qloo-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-tags-api-openapi.yml
- filename: qloo-com-trends-api-openapi.yml
  format: yaml
  label: Qloo Trends API
  slug: qloo-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qloo-com/openapi/qloo-com-trends-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'Take any action that interferes or may interfere with any Service, including but not limited to:'
  agent_onboarding:
    stance: prohibited
    text: Creating user accounts by automated means;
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
    x-probed: https://qloo.com
  train_ai:
    stance: allowed
    text: to use such data in proprietary models to improve future inferences
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Qloo
provenance_date: '2026-11-10'
provider_name: Qloo
provider_slug: qloo-com
slug: qloo-com-ai-preferences
source_date: '2026-11-10'
source_filename: qloo-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.qloo.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Qloo\naid: qloo-com\nurl: https://www.qloo.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: to use such data in proprietary models to improve future inferences\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Creating user accounts by automated means;\nagent_actions:\n  stance: prohibited\n  text: 'Take any action that interferes or may interfere with any Service, including but not limited to:'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://qloo.com\n"
source_yaml_url: https://artifacts.apis.io/qloo-com/ai-preferences/qloo-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Qloo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Cultural-Intelligence
- Data Analytics
- Personalization
---
