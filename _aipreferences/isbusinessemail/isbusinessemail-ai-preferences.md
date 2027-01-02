---
api_specs:
- filename: isbusinessemail-check-api-openapi.yml
  format: yaml
  label: isBusinessEmail Check API
  slug: isbusinessemail-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbusinessemail/openapi/isbusinessemail-check-api-openapi.yml
- filename: isbusinessemail-feedback-api-openapi.yml
  format: yaml
  label: isBusinessEmail Feedback API
  slug: isbusinessemail-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbusinessemail/openapi/isbusinessemail-feedback-api-openapi.yml
- filename: isbusinessemail-health-api-openapi.yml
  format: yaml
  label: isBusinessEmail Health API
  slug: isbusinessemail-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbusinessemail/openapi/isbusinessemail-health-api-openapi.yml
- filename: isbusinessemail-usage-api-openapi.yml
  format: yaml
  label: isBusinessEmail Usage API
  slug: isbusinessemail-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbusinessemail/openapi/isbusinessemail-usage-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, sweep or bulk-harvest our data, lists or verdicts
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
    llms_txt_url: https://isbusinessemail.com/llms.txt
    x-probed: https://isbusinessemail.com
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
name: isBusinessEmail
provenance_date: '2026-11-09'
provider_name: isBusinessEmail
provider_slug: isbusinessemail
slug: isbusinessemail-ai-preferences
source_date: '2026-11-09'
source_filename: isbusinessemail-ai-preferences.yml
source_heading: AI Preferences
source_page: https://isbusinessemail.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: isBusinessEmail\naid: isbusinessemail\nurl: https://isbusinessemail.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, sweep or bulk-harvest our data, lists or verdicts\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://isbusinessemail.com/llms.txt\n  x-probed: https://isbusinessemail.com\n"
source_yaml_url: https://artifacts.apis.io/isbusinessemail/ai-preferences/isbusinessemail-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from isBusinessEmail's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Email Verification
- Business Tools
- EU-hosted
---
