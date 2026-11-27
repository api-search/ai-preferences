---
api_specs:
- filename: skribble-access-api-openapi.yml
  format: yaml
  label: Skribble Access API
  slug: skribble-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-access-api-openapi.yml
- filename: skribble-additional-information-api-openapi.yml
  format: yaml
  label: Skribble Additional Information API
  slug: skribble-additional-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-additional-information-api-openapi.yml
- filename: skribble-billing-and-credits-api-openapi.yml
  format: yaml
  label: Skribble Billing and Credits API
  slug: skribble-billing-and-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-billing-and-credits-api-openapi.yml
- filename: skribble-document-api-openapi.yml
  format: yaml
  label: Skribble Document API
  slug: skribble-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-document-api-openapi.yml
- filename: skribble-identification-api-openapi.yml
  format: yaml
  label: Skribble Identification API
  slug: skribble-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-identification-api-openapi.yml
- filename: skribble-monitoring-api-openapi.yml
  format: yaml
  label: Skribble Monitoring API
  slug: skribble-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-monitoring-api-openapi.yml
- filename: skribble-report-api-openapi.yml
  format: yaml
  label: Skribble Report API
  slug: skribble-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-report-api-openapi.yml
- filename: skribble-reports-api-openapi.yml
  format: yaml
  label: Skribble Reports API
  slug: skribble-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-reports-api-openapi.yml
- filename: skribble-seal-api-openapi.yml
  format: yaml
  label: Skribble Seal API
  slug: skribble-seal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-seal-api-openapi.yml
- filename: skribble-sendto-api-openapi.yml
  format: yaml
  label: Skribble Send To API
  slug: skribble-sendto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-sendto-api-openapi.yml
- filename: skribble-signature-api-openapi.yml
  format: yaml
  label: Skribble Signature API
  slug: skribble-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-signature-api-openapi.yml
- filename: skribble-signature-attachment-api-openapi.yml
  format: yaml
  label: Skribble Signature Attachment API
  slug: skribble-signature-attachment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-signature-attachment-api-openapi.yml
- filename: skribble-signature-handling-api-openapi.yml
  format: yaml
  label: Skribble Signature Handling API
  slug: skribble-signature-handling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-signature-handling-api-openapi.yml
- filename: skribble-signature-observer-api-openapi.yml
  format: yaml
  label: Skribble Signature Observer API
  slug: skribble-signature-observer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-signature-observer-api-openapi.yml
- filename: skribble-signature-signer-api-openapi.yml
  format: yaml
  label: Skribble Signature Signer API
  slug: skribble-signature-signer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-signature-signer-api-openapi.yml
- filename: skribble-user-api-openapi.yml
  format: yaml
  label: Skribble User API
  slug: skribble-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-user-api-openapi.yml
- filename: skribble-validation-api-openapi.yml
  format: yaml
  label: Skribble Validation API
  slug: skribble-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skribble/openapi/skribble-validation-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: shall not import malicious software (such as viruses, malware, trojans, viruses, scripts), other computer codes, files or programs (such as browsers with scraping and crawling functions) into the Skribble Services.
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
    x-probed: https://www.skribble.com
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
name: Skribble
provenance_date: '2026-11-10'
provider_name: Skribble
provider_slug: skribble
slug: skribble-ai-preferences
source_date: '2026-11-10'
source_filename: skribble-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.skribble.com/en-eu/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Skribble\naid: skribble\nurl: https://www.skribble.com/en-eu/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: shall not import malicious software (such as viruses, malware, trojans, viruses, scripts), other computer\n    codes, files or programs (such as browsers with scraping and crawling functions) into the Skribble Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.skribble.com\n"
source_yaml_url: https://artifacts.apis.io/skribble/ai-preferences/skribble-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Skribble's own page on 2026-11-10.
synthetic: false
tags:
- Company
- E-Signature
- Digital Signature
- Qualified Electronic Signature
- Signature Validation
- eIDAS
- Switzerland
---
