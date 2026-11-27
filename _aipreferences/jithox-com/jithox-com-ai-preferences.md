---
api_specs:
- filename: jithox-com-iban-api-openapi.yml
  format: yaml
  label: jithox-com Iban API
  slug: jithox-com-iban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jithox-com/openapi/jithox-com-iban-api-openapi.yml
- filename: jithox-com-invoice-api-openapi.yml
  format: yaml
  label: jithox-com Invoice API
  slug: jithox-com-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jithox-com/openapi/jithox-com-invoice-api-openapi.yml
- filename: jithox-com-payment-api-openapi.yml
  format: yaml
  label: jithox-com Payment API
  slug: jithox-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jithox-com/openapi/jithox-com-payment-api-openapi.yml
- filename: jithox-com-peppol-api-openapi.yml
  format: yaml
  label: jithox-com Peppol API
  slug: jithox-com-peppol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jithox-com/openapi/jithox-com-peppol-api-openapi.yml
- filename: jithox-com-vat-api-openapi.yml
  format: yaml
  label: jithox-com Vat API
  slug: jithox-com-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jithox-com/openapi/jithox-com-vat-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: A real-world action — sending an e-mail, sending an invoice — happens only after you approve that exact action, exactly once, with a receipt.
  agent_onboarding:
    stance: allowed
    text: The five free tools below require no account, card or token; this is not a temporary trial.
  agent_purchases:
    stance: conditional
    text: The three priced tools require verified access and sufficient balance or applicable trial credit.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://jithox.com/llms.txt
    x-probed: https://jithox.com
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
name: jithox-com
provenance_date: '2026-11-09'
provider_name: jithox-com
provider_slug: jithox-com
slug: jithox-com-ai-preferences
source_date: '2026-11-09'
source_filename: jithox-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://jithox.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: jithox-com\naid: jithox-com\nurl: https://jithox.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: The five free tools below require no account, card or token; this is not a temporary trial.\nagent_actions:\n  stance: conditional\n  text: A real-world action — sending an e-mail, sending an invoice — happens only after you approve that exact\n    action, exactly once, with a receipt.\nagent_purchases:\n  stance: conditional\n  text: The three\
  \ priced tools require verified access and sufficient balance or applicable trial credit.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://jithox.com/llms.txt\n  x-probed: https://jithox.com\n"
source_yaml_url: https://artifacts.apis.io/jithox-com/ai-preferences/jithox-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from jithox-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Automation
- Back Office
- Tools
---
