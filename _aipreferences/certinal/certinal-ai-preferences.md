---
api_specs:
- filename: certinal-auth-api-openapi.yml
  format: yaml
  label: Certinal Auth API
  slug: certinal-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certinal/openapi/certinal-auth-api-openapi.yml
- filename: certinal-rssp-api-openapi.yml
  format: yaml
  label: Certinal Rssp API
  slug: certinal-rssp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certinal/openapi/certinal-rssp-api-openapi.yml
claim_count: 0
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
    text: Certinal may use artificial intelligence(AI) capabilities in its Certinal Application
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://certinal.com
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
name: Certinal
provenance_date: '2026-11-09'
provider_name: Certinal
provider_slug: certinal
slug: certinal-ai-preferences
source_date: '2026-11-09'
source_filename: certinal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://certinal.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Certinal\naid: certinal\nurl: https://certinal.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: Certinal may use artificial intelligence(AI) capabilities in its Certinal Application\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://certinal.com\n"
source_yaml_url: https://artifacts.apis.io/certinal/ai-preferences/certinal-ai-preferences.yml
stated_fields: []
summary_line: 0 quoted statements, read from Certinal's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Consent
- Compliance
- E-Signature
- EHR Integration
- Regulatory
---
