---
api_specs:
- filename: docontrol-authentication-api-openapi.yml
  format: yaml
  label: DoControl Authentication API
  slug: docontrol-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docontrol/openapi/docontrol-authentication-api-openapi.yml
- filename: docontrol-graph-ql-api-openapi.yml
  format: yaml
  label: DoControl Graph QL API
  slug: docontrol-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docontrol/openapi/docontrol-graph-ql-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use robots, crawlers and similar applications to scrape, harvest, collect or compile content from or through the Service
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
    x-probed: https://www.docontrol.io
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
name: DoControl
provenance_date: '2026-11-09'
provider_name: DoControl
provider_slug: docontrol
slug: docontrol-ai-preferences
source_date: '2026-11-09'
source_filename: docontrol-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.docontrol.io/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DoControl\naid: docontrol\nurl: https://www.docontrol.io/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use robots, crawlers and similar applications to scrape, harvest, collect or compile content from or through\n    the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://www.docontrol.io\n"
source_yaml_url: https://artifacts.apis.io/docontrol/ai-preferences/docontrol-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from DoControl's own page on 2026-11-09.
synthetic: false
tags:
- Data Security
- SaaS Security
- Data Access Governance
- Data Loss Prevention
- Insider Risk Management
- SSPM
- GraphQL
- MCP
---
