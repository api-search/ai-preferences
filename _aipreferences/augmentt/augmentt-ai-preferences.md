---
api_specs:
- filename: augmentt-customers-api-openapi.yml
  format: yaml
  label: Augmentt Customers API
  slug: augmentt-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augmentt/openapi/augmentt-customers-api-openapi.yml
- filename: augmentt-licensing-api-openapi.yml
  format: yaml
  label: Augmentt Licensing API
  slug: augmentt-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augmentt/openapi/augmentt-licensing-api-openapi.yml
- filename: augmentt-security-reports-api-openapi.yml
  format: yaml
  label: Augmentt Security Reports API
  slug: augmentt-security-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augmentt/openapi/augmentt-security-reports-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (j) work around any technical limitations in the Services or use any tool to enable features or functionalities that are otherwise disabled in the Services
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
    llms_txt_url: https://www.augmentt.com/llms.txt
    x-probed: https://www.augmentt.com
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
name: Augmentt
provenance_date: '2026-11-09'
provider_name: Augmentt
provider_slug: augmentt
slug: augmentt-ai-preferences
source_date: '2026-11-09'
source_filename: augmentt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.augmentt.com/subscription-agreement/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Augmentt\naid: augmentt\nurl: https://www.augmentt.com/subscription-agreement/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (j) work around any technical limitations in the Services or use any tool to enable features or functionalities\n    that are otherwise disabled in the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.augmentt.com/llms.txt\n  x-probed: https://www.augmentt.com\n"
source_yaml_url: https://artifacts.apis.io/augmentt/ai-preferences/augmentt-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Augmentt's own page on 2026-11-09.
synthetic: false
tags:
- MSP
- Microsoft 365
- SaaS Management
- SaaS Security
- Shadow IT
- Security Posture
- Compliance
- License Management
- Multi-Tenant
- Reporting
---
