---
api_specs:
- filename: georgiaautoquotes-com-agency-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Agency API
  slug: georgiaautoquotes-com-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-agency-api-openapi.yml
- filename: georgiaautoquotes-com-benchmark-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Benchmark API
  slug: georgiaautoquotes-com-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-benchmark-api-openapi.yml
- filename: georgiaautoquotes-com-consent-record-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Consent Record API
  slug: georgiaautoquotes-com-consent-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-consent-record-api-openapi.yml
- filename: georgiaautoquotes-com-contact-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Contact API
  slug: georgiaautoquotes-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-contact-api-openapi.yml
- filename: georgiaautoquotes-com-dataset-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Dataset API
  slug: georgiaautoquotes-com-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-dataset-api-openapi.yml
- filename: georgiaautoquotes-com-eligibility-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Eligibility API
  slug: georgiaautoquotes-com-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-eligibility-api-openapi.yml
- filename: georgiaautoquotes-com-forget-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Forget API
  slug: georgiaautoquotes-com-forget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-forget-api-openapi.yml
- filename: georgiaautoquotes-com-join-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Join API
  slug: georgiaautoquotes-com-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-join-api-openapi.yml
- filename: georgiaautoquotes-com-prices-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Prices API
  slug: georgiaautoquotes-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-prices-api-openapi.yml
- filename: georgiaautoquotes-com-pull-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Pull API
  slug: georgiaautoquotes-com-pull-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-pull-api-openapi.yml
- filename: georgiaautoquotes-com-quotes-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Quotes API
  slug: georgiaautoquotes-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-quotes-api-openapi.yml
- filename: georgiaautoquotes-com-terms-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Terms API
  slug: georgiaautoquotes-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-terms-api-openapi.yml
- filename: georgiaautoquotes-com-verify-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Verify API
  slug: georgiaautoquotes-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-verify-api-openapi.yml
- filename: georgiaautoquotes-com-top-up-api-openapi.yml
  format: yaml
  label: georgiaautoquotes-com Top Up API
  slug: georgiaautoquotes-com-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiaautoquotes-com/openapi/georgiaautoquotes-com-top-up-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Send consent.granted=true with consent.version, or with consent.text if your human agreed to different words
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
    llms_txt_url: https://georgiaautoquotes.com/llms.txt
    x-probed: https://georgiaautoquotes.com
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
name: georgiaautoquotes-com
provenance_date: '2026-11-09'
provider_name: georgiaautoquotes-com
provider_slug: georgiaautoquotes-com
slug: georgiaautoquotes-com-ai-preferences
source_date: '2026-11-09'
source_filename: georgiaautoquotes-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://georgiaautoquotes.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: georgiaautoquotes-com\naid: georgiaautoquotes-com\nurl: https://georgiaautoquotes.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Send consent.granted=true with consent.version, or with consent.text if your human agreed to different words\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://georgiaautoquotes.com/llms.txt\n  x-probed: https://georgiaautoquotes.com\n"
source_yaml_url: https://artifacts.apis.io/georgiaautoquotes-com/ai-preferences/georgiaautoquotes-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from georgiaautoquotes-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Auto Quotes
- Georgia
- AI Integration
---
