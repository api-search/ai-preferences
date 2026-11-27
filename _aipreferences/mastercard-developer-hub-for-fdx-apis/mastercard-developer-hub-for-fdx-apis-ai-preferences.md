---
api_specs:
- filename: mastercard-developer-hub-for-fdx-apis-application-check-controller-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Application Check Controller API
  slug: mastercard-developer-hub-for-fdx-apis-application-check-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-application-check-controller-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-consent-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Consent API
  slug: mastercard-developer-hub-for-fdx-apis-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-consent-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-data-resource-apis-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Data Resource APIs API
  slug: mastercard-developer-hub-for-fdx-apis-data-resource-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-data-resource-apis-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-dynamic-client-registration-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Dynamic Client Registration API
  slug: mastercard-developer-hub-for-fdx-apis-dynamic-client-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-dynamic-client-registration-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-non-par-authorize-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Non PAR Authorize API
  slug: mastercard-developer-hub-for-fdx-apis-non-par-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-non-par-authorize-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-par-rar-authorize-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs PAR+RAR Authorize API
  slug: mastercard-developer-hub-for-fdx-apis-par-rar-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-par-rar-authorize-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-resource-token-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Resource Token API
  slug: mastercard-developer-hub-for-fdx-apis-resource-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-resource-token-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-token-introspection-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Token Introspection API
  slug: mastercard-developer-hub-for-fdx-apis-token-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-token-introspection-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-upload-data-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs Upload Data API
  slug: mastercard-developer-hub-for-fdx-apis-upload-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-upload-data-api-openapi.yml
- filename: mastercard-developer-hub-for-fdx-apis-user-apis-api-openapi.yml
  format: yaml
  label: Mastercard Developer Hub for FDX APIs User APIs API
  slug: mastercard-developer-hub-for-fdx-apis-user-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/openapi/mastercard-developer-hub-for-fdx-apis-user-apis-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may not use automated systems (e.g., robots, spiders, etc.) to access the Site except by use of an Access Tool.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: in accordance with the specific purpose for which an Access Tool makes it available as described in Mastercard documentation or functionality
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://mastercard.com
  train_ai:
    stance: prohibited
    text: may not be used, whether directly or indirectly, to train, fine-tune, or otherwise improve any Third-Party AI
  train_genai:
    stance: prohibited
    text: including any large language model (“LLM”) that you connect to, or cause to be connected to, via use of an Access Tool (collectively, "Third-Party AI")
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mastercard Developer Hub for FDX APIs
provenance_date: '2026-11-10'
provider_name: Mastercard Developer Hub for FDX APIs
provider_slug: mastercard-developer-hub-for-fdx-apis
slug: mastercard-developer-hub-for-fdx-apis-ai-preferences
source_date: '2026-11-10'
source_filename: mastercard-developer-hub-for-fdx-apis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developer.mastercard.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mastercard Developer Hub for FDX APIs\naid: mastercard-developer-hub-for-fdx-apis\nurl: https://developer.mastercard.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: may not be used, whether directly or indirectly, to train, fine-tune, or otherwise improve any Third-Party\n    AI\ntrain_genai:\n  stance: prohibited\n  text: including any large language model (“LLM”) that you connect to, or cause to be connected to, via use of\n    an Access Tool (collectively, \"Third-Party AI\")\nai_use:\n  stance: conditional\n  text: in accordance with the specific purpose for which\
  \ an Access Tool makes it available as described in Mastercard\n    documentation or functionality\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may not use automated systems (e.g., robots, spiders, etc.) to access the Site except by use of an Access\n    Tool.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mastercard.com\n"
source_yaml_url: https://artifacts.apis.io/mastercard-developer-hub-for-fdx-apis/ai-preferences/mastercard-developer-hub-for-fdx-apis-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Mastercard Developer Hub for FDX APIs's own page on 2026-11-10.
synthetic: false
tags:
- Banking
- FDX
- Open Banking
---
