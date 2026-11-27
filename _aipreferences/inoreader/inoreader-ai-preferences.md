---
api_specs:
- filename: inoreader-accounts-api-openapi.yml
  format: yaml
  label: Inoreader Accounts API
  slug: inoreader-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inoreader/openapi/inoreader-accounts-api-openapi.yml
- filename: inoreader-oauth2-api-openapi.yml
  format: yaml
  label: Inoreader Oauth2 API
  slug: inoreader-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inoreader/openapi/inoreader-oauth2-api-openapi.yml
- filename: inoreader-reader-api-openapi.yml
  format: yaml
  label: Inoreader Reader API
  slug: inoreader-reader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inoreader/openapi/inoreader-reader-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Automated registrations for SPAM, SCAM, SEO boosting and other similar purposes;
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
    llms_txt_url: https://www.inoreader.com/llms.txt
    x-probed: https://inoreader.com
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
name: Inoreader
provenance_date: '2026-11-09'
provider_name: Inoreader
provider_slug: inoreader
slug: inoreader-ai-preferences
source_date: '2026-11-09'
source_filename: inoreader-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.inoreader.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Inoreader\naid: inoreader\nurl: https://www.inoreader.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Automated registrations for SPAM, SCAM, SEO boosting and other similar purposes;\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.inoreader.com/llms.txt\n  x-probed: https://inoreader.com\n"
source_yaml_url: https://artifacts.apis.io/inoreader/ai-preferences/inoreader-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Inoreader's own page on 2026-11-09.
synthetic: false
tags:
- Company
- RSS
- Content Aggregation
- Productivity
---
