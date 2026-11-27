---
api_specs:
- filename: enzo-health-workflow-runs-api-openapi.yml
  format: yaml
  label: Enzo Health Workflow Runs API
  slug: enzo-health-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enzo-health/openapi/enzo-health-workflow-runs-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Except for ADA accessibility purposes, you may not use any automated systems (e.g., robots, crawlers, spiders, artificial intelligence, machine learning) to access or view the Platform.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Except for ADA accessibility purposes, you may not use any automated systems (e.g., robots, crawlers, spiders, artificial intelligence, machine learning) to access or view the Platform.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.enzo.health/llms.txt
    x-probed: https://www.enzo.health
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
name: Enzo Health
provenance_date: '2026-11-09'
provider_name: Enzo Health
provider_slug: enzo-health
slug: enzo-health-ai-preferences
source_date: '2026-11-09'
source_filename: enzo-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.enzo.health/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Enzo Health\naid: enzo-health\nurl: https://www.enzo.health/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: Except for ADA accessibility purposes, you may not use any automated systems (e.g., robots, crawlers, spiders,\n    artificial intelligence, machine learning) to access or view the Platform.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Except for ADA accessibility purposes, you may not use any automated systems (e.g., robots,\
  \ crawlers, spiders,\n    artificial intelligence, machine learning) to access or view the Platform.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.enzo.health/llms.txt\n  x-probed: https://www.enzo.health\n"
source_yaml_url: https://artifacts.apis.io/enzo-health/ai-preferences/enzo-health-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Enzo Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Home Care
- Electronic Health Records
- Healthcare
- Software-as-a-Service
---
