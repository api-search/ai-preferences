---
api_specs:
- filename: fleetai-com-account-api-openapi.yml
  format: yaml
  label: Fleet Account API
  slug: fleetai-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-account-api-openapi.yml
- filename: fleetai-com-browsers-api-openapi.yml
  format: yaml
  label: Fleet Browsers API
  slug: fleetai-com-browsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-browsers-api-openapi.yml
- filename: fleetai-com-cost-attribution-api-openapi.yml
  format: yaml
  label: Fleet Cost Attribution API
  slug: fleetai-com-cost-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-cost-attribution-api-openapi.yml
- filename: fleetai-com-instances-api-openapi.yml
  format: yaml
  label: Fleet Instances API
  slug: fleetai-com-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-instances-api-openapi.yml
- filename: fleetai-com-jobs-api-openapi.yml
  format: yaml
  label: Fleet Jobs API
  slug: fleetai-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-jobs-api-openapi.yml
- filename: fleetai-com-matg-api-openapi.yml
  format: yaml
  label: Fleet Matg API
  slug: fleetai-com-matg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-matg-api-openapi.yml
- filename: fleetai-com-provenance-audits-api-openapi.yml
  format: yaml
  label: Fleet Provenance Audits API
  slug: fleetai-com-provenance-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-provenance-audits-api-openapi.yml
- filename: fleetai-com-seed-gen-api-openapi.yml
  format: yaml
  label: Fleet Seed Gen API
  slug: fleetai-com-seed-gen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-seed-gen-api-openapi.yml
- filename: fleetai-com-seeds-api-openapi.yml
  format: yaml
  label: Fleet Seeds API
  slug: fleetai-com-seeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-seeds-api-openapi.yml
- filename: fleetai-com-sessions-api-openapi.yml
  format: yaml
  label: Fleet Sessions API
  slug: fleetai-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-sessions-api-openapi.yml
- filename: fleetai-com-task-groups-api-openapi.yml
  format: yaml
  label: Fleet Task Groups API
  slug: fleetai-com-task-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-task-groups-api-openapi.yml
- filename: fleetai-com-tasks-api-openapi.yml
  format: yaml
  label: Fleet Tasks API
  slug: fleetai-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-tasks-api-openapi.yml
- filename: fleetai-com-verifiers-api-openapi.yml
  format: yaml
  label: Fleet Verifiers API
  slug: fleetai-com-verifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-verifiers-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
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
    llms_txt_url: null
    x-probed: https://fleetai.com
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
name: Fleet
provenance_date: '2026-11-09'
provider_name: Fleet
provider_slug: fleetai-com
slug: fleetai-com-ai-preferences
source_date: '2026-11-09'
source_filename: fleetai-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fleetai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fleet\naid: fleetai-com\nurl: https://fleetai.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: prohibited\n  text:\
  \ Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fleetai.com\n"
source_yaml_url: https://artifacts.apis.io/fleetai-com/ai-preferences/fleetai-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Fleet's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Reinforcement Learning Environments
- Evaluation
- Simulation
- Training Data
---
