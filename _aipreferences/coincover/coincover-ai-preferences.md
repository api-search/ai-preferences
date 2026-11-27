---
api_specs:
- filename: coincover-backup-api-openapi.yml
  format: yaml
  label: Coincover Backup API
  slug: coincover-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-backup-api-openapi.yml
- filename: coincover-backups-api-openapi.yml
  format: yaml
  label: Coincover Backups API
  slug: coincover-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-backups-api-openapi.yml
- filename: coincover-key-api-openapi.yml
  format: yaml
  label: Coincover Key API
  slug: coincover-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-key-api-openapi.yml
- filename: coincover-keys-api-openapi.yml
  format: yaml
  label: Coincover Keys API
  slug: coincover-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-keys-api-openapi.yml
- filename: coincover-partner-api-openapi.yml
  format: yaml
  label: Coincover Partner API
  slug: coincover-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-partner-api-openapi.yml
- filename: coincover-secure-api-openapi.yml
  format: yaml
  label: Coincover Secure API
  slug: coincover-secure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-secure-api-openapi.yml
- filename: coincover-verification-api-openapi.yml
  format: yaml
  label: Coincover Verification API
  slug: coincover-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincover/openapi/coincover-verification-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any “robot”, “bot”, “spider”, “scraper” or other automated device, program, tool, algorithm, code, process, or methodology to access, obtain, copy, monitor, or republish any portion of the site or any data, content, information, or services accessed via the same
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
    x-probed: https://www.coincover.com
  train_ai:
    stance: prohibited
    text: You shall not conduct, facilitate, authorise, or permit any text or data mining or web scraping in relation to our site
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Coincover
provenance_date: '2026-11-09'
provider_name: Coincover
provider_slug: coincover
slug: coincover-ai-preferences
source_date: '2026-11-09'
source_filename: coincover-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.coincover.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Coincover\naid: coincover\nurl: https://www.coincover.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not conduct, facilitate, authorise, or permit any text or data mining or web scraping in relation\n    to our site\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: any “robot”, “bot”, “spider”, “scraper” or other automated device, program, tool, algorithm, code, process,\n    or methodology to access, obtain, copy, monitor,\
  \ or republish any portion of the site or any data, content,\n    information, or services accessed via the same\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.coincover.com\n"
source_yaml_url: https://artifacts.apis.io/coincover/ai-preferences/coincover-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Coincover's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cryptocurrency
- Security
- Recovery
- Fintech
---
