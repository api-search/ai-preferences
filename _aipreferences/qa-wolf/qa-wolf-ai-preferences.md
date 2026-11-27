---
api_specs:
- filename: qa-wolf-ci-api-openapi.yml
  format: yaml
  label: QA Wolf CI API
  slug: qa-wolf-ci-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qa-wolf/openapi/qa-wolf-ci-api-openapi.yml
- filename: qa-wolf-webhooks-api-openapi.yml
  format: yaml
  label: QA Wolf Webhooks API
  slug: qa-wolf-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qa-wolf/openapi/qa-wolf-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or search the Platform (or download any data or content contained therein or transmitted thereby) through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers or any other similar data mining tools) other than software or Platform features provided by Provider for use expressly for such purposes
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
    llms_txt_url: null
    x-probed: https://www.qawolf.com
  train_ai:
    stance: allowed
    text: including using such Client Provided Materials in an aggregated and/or de-identified form, including but not limited for running analytics, machine learning, or training AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: QA Wolf
provenance_date: '2026-11-10'
provider_name: QA Wolf
provider_slug: qa-wolf
slug: qa-wolf-ai-preferences
source_date: '2026-11-10'
source_filename: qa-wolf-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.qawolf.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: QA Wolf\naid: qa-wolf\nurl: https://www.qawolf.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: including using such Client Provided Materials in an aggregated and/or de-identified form, including but\n    not limited for running analytics, machine learning, or training AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or search the Platform (or download any data or content contained therein or transmitted thereby)\n \
  \   through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers\n    or any other similar data mining tools) other than software or Platform features provided by Provider for use\n    expressly for such purposes\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.qawolf.com\n"
source_yaml_url: https://artifacts.apis.io/qa-wolf/ai-preferences/qa-wolf-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from QA Wolf's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Developer Tools
- Testing
- Test Automation
- QA
- CI/CD
- Playwright
---
