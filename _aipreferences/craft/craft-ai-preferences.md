---
api_specs:
- filename: craft-openapi-generated.yml
  format: yaml
  label: Craft API
  slug: craft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft/openapi/_ae-authored/craft-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawlers or other automatic device, process, software or queries that intercepts, “mines,” scrapes or otherwise accesses the Service to monitor, extract, copy or collect information or data from or through the Service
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
    llms_txt_url: https://www.craft.do/llms.txt
    x-probed: https://www.craft.do
  train_ai:
    stance: prohibited
    text: Craft does not use your User Content, and does not permit any of its service providers or subprocessors to use your User Content, to train, fine-tune, or otherwise improve any artificial intelligence or machine learning models used to provide the Service or any AI feature within it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: craft
provenance_date: '2026-11-09'
provider_name: Craft
provider_slug: craft
slug: craft-ai-preferences
source_date: '2026-11-09'
source_filename: craft-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.craft.do/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: craft\naid: craft\nurl: https://www.craft.do/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Craft does not use your User Content, and does not permit any of its service providers or subprocessors\n    to use your User Content, to train, fine-tune, or otherwise improve any artificial intelligence or machine learning\n    models used to provide the Service or any AI feature within it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any\
  \ robot, spider, crawlers or other automatic device, process, software or queries that intercepts,\n    “mines,” scrapes or otherwise accesses the Service to monitor, extract, copy or collect information or data\n    from or through the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.craft.do/llms.txt\n  x-probed: https://www.craft.do\n"
source_yaml_url: https://artifacts.apis.io/craft/ai-preferences/craft-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from craft's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Productivity
- Notes
- Documents
- Note Taking
- Task
- Collaboration
- Writing
- Artificial Intelligence
- MCP
- Extensions
---
