---
api_specs:
- filename: agechecker-net-sessions-api-openapi.yml
  format: yaml
  label: AgeChecker.Net Sessions API
  slug: agechecker-net-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agechecker-net/openapi/agechecker-net-sessions-api-openapi.yml
- filename: agechecker-net-verification-api-openapi.yml
  format: yaml
  label: AgeChecker.Net Verification API
  slug: agechecker-net-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agechecker-net/openapi/agechecker-net-verification-api-openapi.yml
- filename: agechecker-net-webhooks-api-openapi.yml
  format: yaml
  label: AgeChecker.Net Webhooks API
  slug: agechecker-net-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agechecker-net/openapi/agechecker-net-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, bot, spider, crawler, scraper, site search / retrieval application, proxy or other manual or automatic device, method or process to access, retrieve, index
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
    llms_txt_url: https://agechecker.net/llms.txt
    x-probed: https://agechecker.net
  train_ai:
    stance: conditional
    text: use Platform data, outputs, results, screenshots, logs, documentation, workflows, performance information, pricing information, error messages, user interfaces, API responses, or other non-public information obtained from the Platform or Services to train, tune
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AgeChecker.Net
provenance_date: '2026-11-09'
provider_name: AgeChecker.Net
provider_slug: agechecker-net
slug: agechecker-net-ai-preferences
source_date: '2026-11-09'
source_filename: agechecker-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agechecker.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgeChecker.Net\naid: agechecker-net\nurl: https://agechecker.net/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: use Platform data, outputs, results, screenshots, logs, documentation, workflows, performance information,\n    pricing information, error messages, user interfaces, API responses, or other non-public information obtained\n    from the Platform or Services to train, tune\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: Use any robot, bot, spider, crawler, scraper, site search / retrieval application, proxy or other manual\n    or automatic device, method or process to access, retrieve, index\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agechecker.net/llms.txt\n  x-probed: https://agechecker.net\n"
source_yaml_url: https://artifacts.apis.io/agechecker-net/ai-preferences/agechecker-net-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from AgeChecker.Net's own page on 2026-11-09.
synthetic: false
tags:
- Age Verification
- Identity
- Compliance
- Regulatory
- E-Commerce
---
