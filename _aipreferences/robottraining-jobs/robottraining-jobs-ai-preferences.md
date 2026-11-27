---
api_specs:
- filename: robottraining-jobs-pay-csv-api-openapi.yml
  format: yaml
  label: RobotTraining.jobs Pay.csv API
  slug: robottraining-jobs-pay-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robottraining-jobs/openapi/robottraining-jobs-pay-csv-api-openapi.yml
- filename: robottraining-jobs-pay-json-api-openapi.yml
  format: yaml
  label: RobotTraining.jobs Pay.json API
  slug: robottraining-jobs-pay-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robottraining-jobs/openapi/robottraining-jobs-pay-json-api-openapi.yml
- filename: robottraining-jobs-roles-json-api-openapi.yml
  format: yaml
  label: RobotTraining.jobs Roles.json API
  slug: robottraining-jobs-roles-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robottraining-jobs/openapi/robottraining-jobs-roles-json-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: reach the Service or collect data from it with bots, scrapers, crawlers, or other automated means, unless we or applicable law expressly allow it;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Automated and AI-assisted tools may run, curate, or generate all or part of the Service.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://robottraining.jobs/llms.txt
    x-probed: https://robottraining.jobs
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
name: RobotTraining.jobs
provenance_date: '2026-11-10'
provider_name: RobotTraining.jobs
provider_slug: robottraining-jobs
slug: robottraining-jobs-ai-preferences
source_date: '2026-11-10'
source_filename: robottraining-jobs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://robottraining.jobs/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RobotTraining.jobs\naid: robottraining-jobs\nurl: https://robottraining.jobs/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Automated and AI-assisted tools may run, curate, or generate all or part of the Service.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: reach the Service or collect data from it with bots, scrapers, crawlers, or other automated means, unless\n    we or applicable law expressly allow it;\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://robottraining.jobs/llms.txt\n  x-probed: https://robottraining.jobs\n"
source_yaml_url: https://artifacts.apis.io/robottraining-jobs/ai-preferences/robottraining-jobs-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from RobotTraining.jobs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Job Board
- Robotics
- Employment
- Artificial Intelligence
---
