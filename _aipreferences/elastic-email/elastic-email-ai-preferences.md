---
api_specs:
- filename: elastic-email-elastic-email-api-api-openapi.yml
  format: yaml
  label: Elastic Email Elastic Email API
  slug: elastic-email-elastic-email-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-email/openapi/elastic-email-elastic-email-api-api-openapi.yml
- filename: elastic-email-emails-api-openapi.yml
  format: yaml
  label: Elastic Email Emails API
  slug: elastic-email-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-email/openapi/elastic-email-emails-api-openapi.yml
- filename: elastic-email-hooks-api-openapi.yml
  format: yaml
  label: Elastic Email Hooks API
  slug: elastic-email-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-email/openapi/elastic-email-hooks-api-openapi.yml
- filename: elastic-email-webhook-api-openapi.yml
  format: yaml
  label: Elastic Email Webhook API
  slug: elastic-email-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-email/openapi/elastic-email-webhook-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: in case you use within our service such AI support tool
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://elasticemail.com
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
name: Elastic Email
provenance_date: '2026-11-09'
provider_name: Elastic Email
provider_slug: elastic-email
slug: elastic-email-ai-preferences
source_date: '2026-11-09'
source_filename: elastic-email-ai-preferences.yml
source_heading: AI Preferences
source_page: https://elasticemail.com/resources/usage-policies/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Elastic Email\naid: elastic-email\nurl: https://elasticemail.com/resources/usage-policies/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: in case you use within our service such AI support tool\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://elasticemail.com\n"
source_yaml_url: https://artifacts.apis.io/elastic-email/ai-preferences/elastic-email-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Elastic Email's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Email
- Marketing
- Software-as-a-Service
---
