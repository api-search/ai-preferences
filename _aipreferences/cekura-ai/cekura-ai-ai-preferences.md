---
api_specs:
- filename: cekura-ai-ai-agents-api-openapi.yml
  format: yaml
  label: Cekura AI Agents API
  slug: cekura-ai-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-ai-agents-api-openapi.yml
- filename: cekura-ai-call-logs-api-openapi.yml
  format: yaml
  label: Cekura Call Logs API
  slug: cekura-ai-call-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-call-logs-api-openapi.yml
- filename: cekura-ai-dashboards-api-openapi.yml
  format: yaml
  label: Cekura Dashboards API
  slug: cekura-ai-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-dashboards-api-openapi.yml
- filename: cekura-ai-evaluators-api-openapi.yml
  format: yaml
  label: Cekura Evaluators API
  slug: cekura-ai-evaluators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-evaluators-api-openapi.yml
- filename: cekura-ai-metrics-api-openapi.yml
  format: yaml
  label: Cekura Metrics API
  slug: cekura-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-metrics-api-openapi.yml
- filename: cekura-ai-observability-api-openapi.yml
  format: yaml
  label: Cekura Observability API
  slug: cekura-ai-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-observability-api-openapi.yml
- filename: cekura-ai-results-api-openapi.yml
  format: yaml
  label: Cekura Results API
  slug: cekura-ai-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-results-api-openapi.yml
- filename: cekura-ai-runs-api-openapi.yml
  format: yaml
  label: Cekura Runs API
  slug: cekura-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-runs-api-openapi.yml
- filename: cekura-ai-scenarios-api-openapi.yml
  format: yaml
  label: Cekura Scenarios API
  slug: cekura-ai-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-scenarios-api-openapi.yml
- filename: cekura-ai-schedules-api-openapi.yml
  format: yaml
  label: Cekura Schedules API
  slug: cekura-ai-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-schedules-api-openapi.yml
- filename: cekura-ai-slack-api-openapi.yml
  format: yaml
  label: Cekura Slack API
  slug: cekura-ai-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-slack-api-openapi.yml
- filename: cekura-ai-test-framework-api-openapi.yml
  format: yaml
  label: Cekura Test Framework API
  slug: cekura-ai-test-framework-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-test-framework-api-openapi.yml
- filename: cekura-ai-user-api-openapi.yml
  format: yaml
  label: Cekura User API
  slug: cekura-ai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cekura-ai/openapi/cekura-ai-user-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.cekura.ai/llms.txt
    x-probed: https://cekura.ai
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
name: Cekura
provenance_date: '2026-11-09'
provider_name: Cekura
provider_slug: cekura-ai
slug: cekura-ai-ai-preferences
source_date: '2026-11-09'
source_filename: cekura-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cekura.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cekura\naid: cekura-ai\nurl: https://www.cekura.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases\
  \ on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cekura.ai/llms.txt\n  x-probed: https://cekura.ai\n"
source_yaml_url: https://artifacts.apis.io/cekura-ai/ai-preferences/cekura-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Cekura's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Voice AI
- QA
- Testing
- Benchmarking
---
