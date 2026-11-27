---
api_specs:
- filename: google-cloud-armor-securitypolicyrules-api-openapi.yml
  format: yaml
  label: Google Cloud Armor SecurityPolicyRules API
  slug: google-cloud-armor-securitypolicyrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-armor/openapi/google-cloud-armor-securitypolicyrules-api-openapi.yml
- filename: google-cloud-armor-security-policies-api-openapi.yml
  format: yaml
  label: Google Cloud Armor Security Policies API
  slug: google-cloud-armor-security-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-armor/openapi/google-cloud-armor-security-policies-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.google.com
  train_ai:
    stance: prohibited
    text: Google will only access, use, and otherwise process Customer Data in accordance with the Cloud Data Processing Addendum and will not access, use, or process Customer Data for any other purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Google Cloud Armor
provenance_date: '2026-11-09'
provider_name: Google Cloud Armor
provider_slug: google-cloud-armor
slug: google-cloud-armor-ai-preferences
source_date: '2026-11-09'
source_filename: google-cloud-armor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cloud.google.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Google Cloud Armor\naid: google-cloud-armor\nurl: https://cloud.google.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Google will only access, use, and otherwise process Customer Data in accordance with the Cloud Data Processing\n    Addendum and will not access, use, or process Customer Data for any other purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.google.com\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-armor/ai-preferences/google-cloud-armor-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Google Cloud Armor's own page on 2026-11-09.
synthetic: false
tags:
- DDoS Protection
- Firewall
- Google Cloud
- Security
- WAF
---
