---
api_specs:
- filename: texasautoquotes-com-agency-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Agency API
  slug: texasautoquotes-com-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-agency-api-openapi.yml
- filename: texasautoquotes-com-benchmark-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Benchmark API
  slug: texasautoquotes-com-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-benchmark-api-openapi.yml
- filename: texasautoquotes-com-consent-record-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Consent Record API
  slug: texasautoquotes-com-consent-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-consent-record-api-openapi.yml
- filename: texasautoquotes-com-contact-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Contact API
  slug: texasautoquotes-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-contact-api-openapi.yml
- filename: texasautoquotes-com-dataset-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Dataset API
  slug: texasautoquotes-com-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-dataset-api-openapi.yml
- filename: texasautoquotes-com-eligibility-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Eligibility API
  slug: texasautoquotes-com-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-eligibility-api-openapi.yml
- filename: texasautoquotes-com-forget-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Forget API
  slug: texasautoquotes-com-forget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-forget-api-openapi.yml
- filename: texasautoquotes-com-join-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Join API
  slug: texasautoquotes-com-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-join-api-openapi.yml
- filename: texasautoquotes-com-prices-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Prices API
  slug: texasautoquotes-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-prices-api-openapi.yml
- filename: texasautoquotes-com-pull-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Pull API
  slug: texasautoquotes-com-pull-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-pull-api-openapi.yml
- filename: texasautoquotes-com-quotes-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Quotes API
  slug: texasautoquotes-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-quotes-api-openapi.yml
- filename: texasautoquotes-com-terms-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Terms API
  slug: texasautoquotes-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-terms-api-openapi.yml
- filename: texasautoquotes-com-verify-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Verify API
  slug: texasautoquotes-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-verify-api-openapi.yml
- filename: texasautoquotes-com-top-up-api-openapi.yml
  format: yaml
  label: texasautoquotes-com Top Up API
  slug: texasautoquotes-com-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texasautoquotes-com/openapi/texasautoquotes-com-top-up-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You send the facts. We return indicative prices where licensed.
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
    content_signals: true
    llms_txt_url: https://texasautoquotes.com/llms.txt
    x-probed: https://texasautoquotes.com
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
name: texasautoquotes-com
provenance_date: '2026-11-10'
provider_name: texasautoquotes-com
provider_slug: texasautoquotes-com
slug: texasautoquotes-com-ai-preferences
source_date: '2026-11-10'
source_filename: texasautoquotes-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://texasautoquotes.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: texasautoquotes-com\naid: texasautoquotes-com\nurl: https://texasautoquotes.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You send the facts. We return indicative prices where licensed.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://texasautoquotes.com/llms.txt\n  x-probed: https://texasautoquotes.com\n"
source_yaml_url: https://artifacts.apis.io/texasautoquotes-com/ai-preferences/texasautoquotes-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from texasautoquotes-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Insurance
- Auto
- Texas
- Quotes
- Marketplace
---
