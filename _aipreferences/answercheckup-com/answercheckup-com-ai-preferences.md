---
api_specs:
- filename: answercheckup-com-pricing-api-openapi.yml
  format: yaml
  label: Answer Checkup Pricing API
  slug: answercheckup-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answercheckup-com/openapi/answercheckup-com-pricing-api-openapi.yml
- filename: answercheckup-com-report-api-openapi.yml
  format: yaml
  label: Answer Checkup Report API
  slug: answercheckup-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answercheckup-com/openapi/answercheckup-com-report-api-openapi.yml
- filename: answercheckup-com-reports-api-openapi.yml
  format: yaml
  label: Answer Checkup Reports API
  slug: answercheckup-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answercheckup-com/openapi/answercheckup-com-reports-api-openapi.yml
- filename: answercheckup-com-scan-api-openapi.yml
  format: yaml
  label: Answer Checkup Scan API
  slug: answercheckup-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answercheckup-com/openapi/answercheckup-com-scan-api-openapi.yml
- filename: answercheckup-com-scan-details-api-openapi.yml
  format: yaml
  label: Answer Checkup Scan Details API
  slug: answercheckup-com-scan-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answercheckup-com/openapi/answercheckup-com-scan-details-api-openapi.yml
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
    stance: conditional
    text: 'AI agents can pay per report over x402 in USDC. Agent reports are not sold through Link: the agent pays us directly.'
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://answercheckup.com/llms.txt
    x-probed: https://answercheckup.com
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
name: Answer Checkup
provenance_date: '2026-11-09'
provider_name: Answer Checkup
provider_slug: answercheckup-com
slug: answercheckup-com-ai-preferences
source_date: '2026-11-09'
source_filename: answercheckup-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://answercheckup.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Answer Checkup\naid: answercheckup-com\nurl: https://answercheckup.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: conditional\n  text: 'AI agents can pay per report over x402 in USDC. Agent reports are not sold through Link: the agent pays\n    us directly.'\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://answercheckup.com/llms.txt\n  x-probed: https://answercheckup.com\n"
source_yaml_url: https://artifacts.apis.io/answercheckup-com/ai-preferences/answercheckup-com-ai-preferences.yml
stated_fields:
- agent_purchases
summary_line: 1 quoted statement, read from Answer Checkup's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- SEO
- Marketing
- Analytics
- Business
---
