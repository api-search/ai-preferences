---
api_specs:
- filename: signalaf-com-hall-api-openapi.yml
  format: yaml
  label: signalaf-com Hall API
  slug: signalaf-com-hall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalaf-com/openapi/signalaf-com-hall-api-openapi.yml
- filename: signalaf-com-leaderboard-api-openapi.yml
  format: yaml
  label: signalaf-com Leaderboard API
  slug: signalaf-com-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalaf-com/openapi/signalaf-com-leaderboard-api-openapi.yml
- filename: signalaf-com-metrics-api-openapi.yml
  format: yaml
  label: signalaf-com Metrics API
  slug: signalaf-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalaf-com/openapi/signalaf-com-metrics-api-openapi.yml
- filename: signalaf-com-operators-api-openapi.yml
  format: yaml
  label: signalaf-com Operators API
  slug: signalaf-com-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalaf-com/openapi/signalaf-com-operators-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not scrape, overload, or attempt to disrupt the service or its API.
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
    llms_txt_url: https://signalaf.com/llms.txt
    x-probed: https://signalaf.com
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
name: signalaf-com
provenance_date: '2026-11-10'
provider_name: signalaf-com
provider_slug: signalaf-com
slug: signalaf-com-ai-preferences
source_date: '2026-11-10'
source_filename: signalaf-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://signalaf.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: signalaf-com\naid: signalaf-com\nurl: https://signalaf.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not scrape, overload, or attempt to disrupt the service or its API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://signalaf.com/llms.txt\n  x-probed: https://signalaf.com\n"
source_yaml_url: https://artifacts.apis.io/signalaf-com/ai-preferences/signalaf-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from signalaf-com's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Analytics
- Leaderboards
- OpenAPI
- Public APIs
---
