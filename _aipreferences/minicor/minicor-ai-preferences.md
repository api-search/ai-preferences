---
api_specs:
- filename: minicor-external-api-openapi.yml
  format: yaml
  label: Minicor External API
  slug: minicor-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minicor/openapi/minicor-external-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using any automated system, including without limitation "robots", "spiders", "offline readers", etc., to access the Sites;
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://legal.laminar.run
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
name: Minicor
provenance_date: '2026-11-10'
provider_name: Minicor
provider_slug: minicor
slug: minicor-ai-preferences
source_date: '2026-11-10'
source_filename: minicor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.laminar.run/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Minicor\naid: minicor\nurl: https://legal.laminar.run/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using any automated system, including without limitation \"robots\", \"spiders\", \"offline readers\", etc., to\n    access the Sites;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://legal.laminar.run\n"
source_yaml_url: https://artifacts.apis.io/minicor/ai-preferences/minicor-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Minicor's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Desktop Automation
- RPA
- Computer Use Agents
- Workflow Automation
- Healthcare
- Legacy Systems
- AI Agents
- Integration
---
