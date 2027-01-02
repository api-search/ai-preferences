---
api_specs:
- filename: financialfilings-com-openapi.yml
  format: yaml
  label: Financial Filings API
  slug: financial-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-openapi.yml
- filename: financialfilings-com-account-api-openapi.yml
  format: yaml
  label: FinancialFilings Account API
  slug: financialfilings-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-account-api-openapi.yml
- filename: financialfilings-com-agent-account-api-openapi.yml
  format: yaml
  label: FinancialFilings Agent Account API
  slug: financialfilings-com-agent-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-agent-account-api-openapi.yml
- filename: financialfilings-com-companies-api-openapi.yml
  format: yaml
  label: FinancialFilings Companies API
  slug: financialfilings-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-companies-api-openapi.yml
- filename: financialfilings-com-countries-api-openapi.yml
  format: yaml
  label: FinancialFilings Countries API
  slug: financialfilings-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-countries-api-openapi.yml
- filename: financialfilings-com-filing-categories-api-openapi.yml
  format: yaml
  label: FinancialFilings Filing Categories API
  slug: financialfilings-com-filing-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-filing-categories-api-openapi.yml
- filename: financialfilings-com-filing-types-api-openapi.yml
  format: yaml
  label: FinancialFilings Filing Types API
  slug: financialfilings-com-filing-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-filing-types-api-openapi.yml
- filename: financialfilings-com-filings-api-openapi.yml
  format: yaml
  label: FinancialFilings Filings API
  slug: financialfilings-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-filings-api-openapi.yml
- filename: financialfilings-com-financial-data-api-openapi.yml
  format: yaml
  label: FinancialFilings Financial Data API
  slug: financialfilings-com-financial-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-financial-data-api-openapi.yml
- filename: financialfilings-com-isic-classifications-api-openapi.yml
  format: yaml
  label: FinancialFilings ISIC Classifications API
  slug: financialfilings-com-isic-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-isic-classifications-api-openapi.yml
- filename: financialfilings-com-isins-api-openapi.yml
  format: yaml
  label: FinancialFilings ISINs API
  slug: financialfilings-com-isins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-isins-api-openapi.yml
- filename: financialfilings-com-languages-api-openapi.yml
  format: yaml
  label: FinancialFilings Languages API
  slug: financialfilings-com-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-languages-api-openapi.yml
- filename: financialfilings-com-security-listings-api-openapi.yml
  format: yaml
  label: FinancialFilings Security Listings API
  slug: financialfilings-com-security-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-security-listings-api-openapi.yml
- filename: financialfilings-com-sources-api-openapi.yml
  format: yaml
  label: FinancialFilings Sources API
  slug: financialfilings-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-sources-api-openapi.yml
- filename: financialfilings-com-watchlist-api-openapi.yml
  format: yaml
  label: FinancialFilings Watchlist API
  slug: financialfilings-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-watchlist-api-openapi.yml
- filename: financialfilings-com-webhooks-management-api-openapi.yml
  format: yaml
  label: FinancialFilings Webhooks (Management) API
  slug: financialfilings-com-webhooks-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-webhooks-management-api-openapi.yml
claim_count: 2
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
    stance: conditional
    text: providing the Data to a third-party AI service under settings that allow the provider to use it for model training or improvement, unless a separate written agreement with us permits it.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://financialfilings.com/llms.txt
    x-probed: https://financialfilings.com
  train_ai:
    stance: prohibited
    text: (d) training, fine-tuning, or distilling any machine-learning model on the Data, or providing the Data to a third-party AI service under settings that allow the provider to use it for model training or improvement, unless a separate written agreement with us permits it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: FinancialFilings
provenance_date: '2026-11-09'
provider_name: FinancialFilings
provider_slug: financialfilings-com
slug: financialfilings-com-ai-preferences
source_date: '2026-11-09'
source_filename: financialfilings-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://financialfilings.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FinancialFilings\naid: financialfilings-com\nurl: https://financialfilings.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (d) training, fine-tuning, or distilling any machine-learning model on the Data, or providing the Data to\n    a third-party AI service under settings that allow the provider to use it for model training or improvement,\n    unless a separate written agreement with us permits it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: providing the Data to a third-party AI service under settings that allow the provider to\
  \ use it for model\n    training or improvement, unless a separate written agreement with us permits it.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://financialfilings.com/llms.txt\n  x-probed: https://financialfilings.com\n"
source_yaml_url: https://artifacts.apis.io/financialfilings-com/ai-preferences/financialfilings-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from FinancialFilings's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Data
- Filings
- Market Data
- Research
---
