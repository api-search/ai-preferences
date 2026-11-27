---
api_specs:
- filename: p0-security-command-api-openapi.yml
  format: yaml
  label: P0 Security Command API
  slug: p0-security-command-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/p0-security/openapi/p0-security-command-api-openapi.yml
- filename: p0-security-permission-requests-api-openapi.yml
  format: yaml
  label: P0 Security Permission Requests API
  slug: p0-security-permission-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/p0-security/openapi/p0-security-permission-requests-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts, "mines," scrapes, extracts, or otherwise accesses the Website to monitor, extract, copy or collect information or data from or through the Website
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
    llms_txt_url: https://p0.dev/llms.txt
    x-probed: https://p0.dev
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
name: P0 Security
provenance_date: '2026-11-10'
provider_name: P0 Security
provider_slug: p0-security
slug: p0-security-ai-preferences
source_date: '2026-11-10'
source_filename: p0-security-ai-preferences.yml
source_heading: AI Preferences
source_page: https://p0.app/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: P0 Security\naid: p0-security\nurl: https://p0.app/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts,\n    \"mines,\" scrapes, extracts, or otherwise accesses the Website to monitor, extract, copy or collect information\n    or data from or through the Website\nagent_purchases:\n \
  \ stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://p0.dev/llms.txt\n  x-probed: https://p0.dev\n"
source_yaml_url: https://artifacts.apis.io/p0-security/ai-preferences/p0-security-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from P0 Security's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Privileged Access Management
- Identity and Access Management
- Just-In-Time Access
- Cloud Security
- Authorization
- Zero Trust
- Agentic Access
- MCP
---
