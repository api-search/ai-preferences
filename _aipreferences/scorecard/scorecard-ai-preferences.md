---
api_specs:
- filename: scorecard-metrics-api-openapi.yml
  format: yaml
  label: Scorecard Metrics API
  slug: scorecard-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorecard/openapi/scorecard-metrics-api-openapi.yml
- filename: scorecard-projects-api-openapi.yml
  format: yaml
  label: Scorecard Projects API
  slug: scorecard-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorecard/openapi/scorecard-projects-api-openapi.yml
- filename: scorecard-records-api-openapi.yml
  format: yaml
  label: Scorecard Records API
  slug: scorecard-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorecard/openapi/scorecard-records-api-openapi.yml
- filename: scorecard-runs-api-openapi.yml
  format: yaml
  label: Scorecard Runs API
  slug: scorecard-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorecard/openapi/scorecard-runs-api-openapi.yml
- filename: scorecard-systems-api-openapi.yml
  format: yaml
  label: Scorecard Systems API
  slug: scorecard-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorecard/openapi/scorecard-systems-api-openapi.yml
- filename: scorecard-test-cases-api-openapi.yml
  format: yaml
  label: Scorecard Test Cases API
  slug: scorecard-test-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorecard/openapi/scorecard-test-cases-api-openapi.yml
- filename: scorecard-test-sets-api-openapi.yml
  format: yaml
  label: Scorecard Test Sets API
  slug: scorecard-test-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scorecard/openapi/scorecard-test-sets-api-openapi.yml
claim_count: 1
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
    stance: conditional
    text: 'Scorecard sends these requests only to providers with a zero data retention policy: the provider does not store your content after processing a request and does not use it to train models.'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.scorecard.io/llms.txt
    x-probed: https://www.scorecard.io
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
name: Scorecard
provenance_date: '2026-11-10'
provider_name: Scorecard
provider_slug: scorecard
slug: scorecard-ai-preferences
source_date: '2026-11-10'
source_filename: scorecard-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.scorecard.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scorecard\naid: scorecard\nurl: https://www.scorecard.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'Scorecard sends these requests only to providers with a zero data retention policy: the provider does not\n    store your content after processing a request and does not use it to train models.'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.scorecard.io/llms.txt\n  x-probed: https://www.scorecard.io\n"
source_yaml_url: https://artifacts.apis.io/scorecard/ai-preferences/scorecard-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Scorecard's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Agents
- Evaluation
- Testing
- LLM
- Observability
- Simulation
- Developer Tools
- MCP
---
