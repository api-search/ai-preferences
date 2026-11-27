---
api_specs:
- filename: dopesecurity-authorization-api-openapi.yml
  format: yaml
  label: dope.security Authorization API
  slug: dopesecurity-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopesecurity/openapi/dopesecurity-authorization-api-openapi.yml
- filename: dopesecurity-custom-categories-api-openapi.yml
  format: yaml
  label: dope.security Custom Categories API
  slug: dopesecurity-custom-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopesecurity/openapi/dopesecurity-custom-categories-api-openapi.yml
- filename: dopesecurity-endpoints-api-openapi.yml
  format: yaml
  label: dope.security Endpoints API
  slug: dopesecurity-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopesecurity/openapi/dopesecurity-endpoints-api-openapi.yml
- filename: dopesecurity-policies-api-openapi.yml
  format: yaml
  label: dope.security Policies API
  slug: dopesecurity-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopesecurity/openapi/dopesecurity-policies-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (viii) access all or any portion of the Service by means of any crawler, scraper, bot, spider, or any other similar script or automated process
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: data loss prevention content sensitivity & classification analysis of detected external/public content using large language models (referred to as Dopamine)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://dope.security/llms.txt
    x-probed: https://dope.security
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
name: dope.security
provenance_date: '2026-11-09'
provider_name: dope.security
provider_slug: dopesecurity
slug: dopesecurity-ai-preferences
source_date: '2026-11-09'
source_filename: dopesecurity-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dope.security/legal/eula
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: dope.security\naid: dopesecurity\nurl: https://dope.security/legal/eula\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: data loss prevention content sensitivity & classification analysis of detected external/public content using\n    large language models (referred to as Dopamine)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (viii) access all or any portion of the Service by means of any crawler, scraper, bot, spider, or any other\n    similar script\
  \ or automated process\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://dope.security/llms.txt\n  x-probed: https://dope.security\n"
source_yaml_url: https://artifacts.apis.io/dopesecurity/ai-preferences/dopesecurity-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from dope.security's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- Security
- Cybersecurity
- Secure Web Gateway
- SASE
- SSE
- Data Loss Prevention
- CASB
- Endpoint Security
---
