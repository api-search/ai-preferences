---
api_specs:
- filename: doximity-openid-connect-api-openapi.yml
  format: yaml
  label: Doximity OpenID Connect API
  slug: doximity-openid-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doximity/openapi/doximity-openid-connect-api-openapi.yml
- filename: doximity-oauth-api-openapi.yml
  format: yaml
  label: Doximity O Auth API
  slug: doximity-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doximity/openapi/doximity-oauth-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any software, devices, scripts, robots, crawlers, agents, or any other means or process to view, access, mine, extract, or “scrape” the Services or any Content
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
    x-probed: https://www.doximity.com
  train_ai:
    stance: allowed
    text: to create, train, fine-tune, and improve algorithms, artificial intelligence and machine learning models for any purpose
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Doximity
provenance_date: '2026-11-09'
provider_name: Doximity
provider_slug: doximity
slug: doximity-ai-preferences
source_date: '2026-11-09'
source_filename: doximity-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.doximity.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Doximity\naid: doximity\nurl: https://www.doximity.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: to create, train, fine-tune, and improve algorithms, artificial intelligence and machine learning models\n    for any purpose\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any software, devices, scripts, robots, crawlers, agents, or any other means or process to view, access,\n    mine, extract, or “scrape” the Services or any\
  \ Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.doximity.com\n"
source_yaml_url: https://artifacts.apis.io/doximity/ai-preferences/doximity-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Doximity's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health Tech
- Identity
- OAuth
- OpenID Connect
- Authentication
- Physician Network
- Healthcare
- SSO
- Verification
---
