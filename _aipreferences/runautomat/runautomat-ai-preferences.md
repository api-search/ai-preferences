---
api_specs:
- filename: runautomat-extract-api-openapi.yml
  format: yaml
  label: Runautomat Extract API
  slug: runautomat-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runautomat/openapi/runautomat-extract-api-openapi.yml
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
    x-probed: https://runautomat.com
  train_ai:
    stance: prohibited
    text: (g) utilize the Services (including any AI models or derivatives thereof) or Output to train, improve or have trained or improved an AI model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Runautomat
provenance_date: '2026-11-10'
provider_name: Runautomat
provider_slug: runautomat
slug: runautomat-ai-preferences
source_date: '2026-11-10'
source_filename: runautomat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://runautomat.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Runautomat\naid: runautomat\nurl: https://runautomat.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (g) utilize the Services (including any AI models or derivatives thereof) or Output to train, improve or\n    have trained or improved an AI model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or search the Services (or download any data or content contained therein or transmitted thereby)\n    through the use of any\
  \ engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers\n    or any other similar data mining tools)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://runautomat.com/llms.txt\n  x-probed: https://runautomat.com\n"
source_yaml_url: https://artifacts.apis.io/runautomat/ai-preferences/runautomat-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Runautomat's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Automation
- RPA
- Document Processing
- Artificial Intelligence
- Machine Learning
- Data Extraction
- iPaaS
- Agents
---
