---
api_specs:
- filename: deeptrace-chat-api-openapi.yml
  format: yaml
  label: Deeptrace Chat API
  slug: deeptrace-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deeptrace/openapi/deeptrace-chat-api-openapi.yml
- filename: deeptrace-investigations-api-openapi.yml
  format: yaml
  label: Deeptrace Investigations API
  slug: deeptrace-investigations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deeptrace/openapi/deeptrace-investigations-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts, “mines,” scrapes, extracts, or otherwise accesses the Services to monitor, extract, copy or collect information or data from or through the Services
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
    x-probed: https://deeptrace.com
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
name: Deeptrace
provenance_date: '2026-11-09'
provider_name: Deeptrace
provider_slug: deeptrace
slug: deeptrace-ai-preferences
source_date: '2026-11-09'
source_filename: deeptrace-ai-preferences.yml
source_heading: AI Preferences
source_page: https://deeptrace.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Deeptrace\naid: deeptrace\nurl: https://deeptrace.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts,\n    “mines,” scrapes, extracts, or otherwise accesses the Services to monitor, extract, copy or collect information\n    or data from or through the Services\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://deeptrace.com\n"
source_yaml_url: https://artifacts.apis.io/deeptrace/ai-preferences/deeptrace-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Deeptrace's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AIOps
- Site Reliability Engineering
- Observability
- Incident Management
- Root Cause Analysis
- Monitoring
- DevOps
- AI Agents
---
