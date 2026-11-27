---
api_specs:
- filename: aitraining-jobs-pay-csv-api-openapi.yml
  format: yaml
  label: AITraining.jobs Pay.csv API
  slug: aitraining-jobs-pay-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitraining-jobs/openapi/aitraining-jobs-pay-csv-api-openapi.yml
- filename: aitraining-jobs-pay-json-api-openapi.yml
  format: yaml
  label: AITraining.jobs Pay.json API
  slug: aitraining-jobs-pay-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitraining-jobs/openapi/aitraining-jobs-pay-json-api-openapi.yml
- filename: aitraining-jobs-roles-json-api-openapi.yml
  format: yaml
  label: AITraining.jobs Roles.json API
  slug: aitraining-jobs-roles-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitraining-jobs/openapi/aitraining-jobs-roles-json-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated means, such as bots, scrapers, or crawlers, to access or collect data from the Service, except as expressly permitted by us or by applicable law
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: that an AI model reads your CV, keep it with your account, and use it, together with an AI model's reading of it, to rank open roles for you
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aitraining.jobs/llms.txt
    x-probed: https://aitraining.jobs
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
name: AITraining.jobs
provenance_date: '2026-11-09'
provider_name: AITraining.jobs
provider_slug: aitraining-jobs
slug: aitraining-jobs-ai-preferences
source_date: '2026-11-09'
source_filename: aitraining-jobs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aitraining.jobs/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AITraining.jobs\naid: aitraining-jobs\nurl: https://aitraining.jobs/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: that an AI model reads your CV, keep it with your account, and use it, together with an AI model's reading\n    of it, to rank open roles for you\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated means, such as bots, scrapers, or crawlers, to access or collect data from the Service,\n    except as expressly\
  \ permitted by us or by applicable law\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aitraining.jobs/llms.txt\n  x-probed: https://aitraining.jobs\n"
source_yaml_url: https://artifacts.apis.io/aitraining-jobs/ai-preferences/aitraining-jobs-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AITraining.jobs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Job
- Data
- Training
---
