---
api_specs:
- filename: verisoul-account-api-openapi.yml
  format: yaml
  label: Verisoul Account API
  slug: verisoul-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisoul/openapi/verisoul-account-api-openapi.yml
- filename: verisoul-email-api-openapi.yml
  format: yaml
  label: Verisoul Email API
  slug: verisoul-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisoul/openapi/verisoul-email-api-openapi.yml
- filename: verisoul-enrollment-api-openapi.yml
  format: yaml
  label: Verisoul Enrollment API
  slug: verisoul-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisoul/openapi/verisoul-enrollment-api-openapi.yml
- filename: verisoul-list-api-openapi.yml
  format: yaml
  label: Verisoul List API
  slug: verisoul-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisoul/openapi/verisoul-list-api-openapi.yml
- filename: verisoul-phone-api-openapi.yml
  format: yaml
  label: Verisoul Phone API
  slug: verisoul-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisoul/openapi/verisoul-phone-api-openapi.yml
- filename: verisoul-public-api-openapi.yml
  format: yaml
  label: Verisoul Public API
  slug: verisoul-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisoul/openapi/verisoul-public-api-openapi.yml
- filename: verisoul-session-api-openapi.yml
  format: yaml
  label: Verisoul Session API
  slug: verisoul-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisoul/openapi/verisoul-session-api-openapi.yml
- filename: verisoul-verification-api-openapi.yml
  format: yaml
  label: Verisoul Verification API
  slug: verisoul-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisoul/openapi/verisoul-verification-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through use of manual or automated means)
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
    llms_txt_url: https://www.verisoul.ai/llms.txt
    x-probed: https://www.verisoul.ai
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
name: Verisoul
provenance_date: '2026-11-10'
provider_name: Verisoul
provider_slug: verisoul
slug: verisoul-ai-preferences
source_date: '2026-11-10'
source_filename: verisoul-ai-preferences.yml
source_heading: AI Preferences
source_page: https://policies.verisoul.ai/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Verisoul\naid: verisoul\nurl: https://policies.verisoul.ai/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through\n    use of manual or automated means)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://www.verisoul.ai/llms.txt\n  x-probed: https://www.verisoul.ai\n"
source_yaml_url: https://artifacts.apis.io/verisoul/ai-preferences/verisoul-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Verisoul's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fraud Prevention
- Identity Verification
- Fake Account Detection
- Device Fingerprinting
- Email Intelligence
- Bot Detection
- KYC
- Trust and Safety
- Risk Scoring
---
