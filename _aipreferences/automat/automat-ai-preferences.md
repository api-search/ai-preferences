---
api_specs:
- filename: automat-extract-api-openapi.yml
  format: yaml
  label: Automat Extract API
  slug: automat-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automat/openapi/automat-extract-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or search the Services (or download any data or content contained therein or transmitted thereby) through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers or any other similar data mining tools)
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
    llms_txt_url: https://runautomat.com/llms.txt
    x-probed: https://www.runautomat.com
  train_ai:
    stance: conditional
    text: training, tuning, or otherwise improving Workforce Agents, machine learning models, algorithms, and other components of the Automat Platform
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Automat
provenance_date: '2026-11-09'
provider_name: Automat
provider_slug: automat
slug: automat-ai-preferences
source_date: '2026-11-09'
source_filename: automat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://runautomat.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Automat\naid: automat\nurl: https://runautomat.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: training, tuning, or otherwise improving Workforce Agents, machine learning models, algorithms, and other\n    components of the Automat Platform\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or search the Services (or download any data or content contained therein or transmitted thereby)\n    through the use of any engine,\
  \ software, tool, agent, device or mechanism (including spiders, robots, crawlers\n    or any other similar data mining tools)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://runautomat.com/llms.txt\n  x-probed: https://www.runautomat.com\n"
source_yaml_url: https://artifacts.apis.io/automat/ai-preferences/automat-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Automat's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise Saas
- Automation
- RPA
- Document Extraction
- Intelligent Document Processing
- iPaaS
- AI Agents
- Computer Use
- Document Processing
---
