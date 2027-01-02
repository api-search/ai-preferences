---
api_specs:
- filename: lev-account-team-api-openapi.yml
  format: yaml
  label: Lev Account & Team API
  slug: lev-account-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-account-team-api-openapi.yml
- filename: lev-api-keys-api-openapi.yml
  format: yaml
  label: Lev API Keys API
  slug: lev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-api-keys-api-openapi.yml
- filename: lev-billing-api-openapi.yml
  format: yaml
  label: Lev Billing API
  slug: lev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-billing-api-openapi.yml
- filename: lev-companies-api-openapi.yml
  format: yaml
  label: Lev Companies API
  slug: lev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-companies-api-openapi.yml
- filename: lev-contacts-api-openapi.yml
  format: yaml
  label: Lev Contacts API
  slug: lev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-contacts-api-openapi.yml
- filename: lev-deal-financials-api-openapi.yml
  format: yaml
  label: Lev Deal Financials API
  slug: lev-deal-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-deal-financials-api-openapi.yml
- filename: lev-deal-properties-api-openapi.yml
  format: yaml
  label: Lev Deal Properties API
  slug: lev-deal-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-deal-properties-api-openapi.yml
- filename: lev-deal-team-api-openapi.yml
  format: yaml
  label: Lev Deal Team API
  slug: lev-deal-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-deal-team-api-openapi.yml
- filename: lev-deals-api-openapi.yml
  format: yaml
  label: Lev Deals API
  slug: lev-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-deals-api-openapi.yml
- filename: lev-lender-directory-api-openapi.yml
  format: yaml
  label: Lev Lender Directory API
  slug: lev-lender-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-lender-directory-api-openapi.yml
- filename: lev-lev-api-documentation-api-openapi.yml
  format: yaml
  label: Lev API Documentation API
  slug: lev-lev-api-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-lev-api-documentation-api-openapi.yml
- filename: lev-market-data-api-openapi.yml
  format: yaml
  label: Lev Market Data API
  slug: lev-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-market-data-api-openapi.yml
- filename: lev-pipelines-api-openapi.yml
  format: yaml
  label: Lev Pipelines API
  slug: lev-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-pipelines-api-openapi.yml
- filename: lev-placements-api-openapi.yml
  format: yaml
  label: Lev Placements API
  slug: lev-placements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-placements-api-openapi.yml
- filename: lev-quickstart-api-openapi.yml
  format: yaml
  label: Lev Quickstart API
  slug: lev-quickstart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-quickstart-api-openapi.yml
- filename: lev-term-sheets-api-openapi.yml
  format: yaml
  label: Lev Term Sheets API
  slug: lev-term-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-term-sheets-api-openapi.yml
- filename: lev-index-api-openapi.yml
  format: yaml
  label: Lev Index entities API
  slug: lev-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lev/openapi/lev-index-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to "scrape" or download data from any web pages contained in the Service ;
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
    llms_txt_url: https://www.lev.com/llms.txt
    x-probed: https://www.lev.com
  train_ai:
    stance: prohibited
    text: Company does not use Customer Data to train Company 's own general-purpose artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lev
provenance_date: '2026-11-09'
provider_name: Lev
provider_slug: lev
slug: lev-ai-preferences
source_date: '2026-11-09'
source_filename: lev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lev.com/docs/learn/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lev\naid: lev\nurl: https://www.lev.com/docs/learn/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Company does not use Customer Data to train Company 's own general-purpose artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any manual or automated software, devices or other processes (including but not limited to spiders,\n    robots, scrapers, crawlers, avatars, data mining tools or the like) to \"scrape\"\
  \ or download data from any web\n    pages contained in the Service ;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.lev.com/llms.txt\n  x-probed: https://www.lev.com\n"
source_yaml_url: https://artifacts.apis.io/lev/ai-preferences/lev-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Lev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Commercial Real Estate
- Real Estate
- PropTech
- CRE Financing
- Lending
- CRM
- Artificial Intelligence
- AI Agents
- Deal Management
- Market Data
- Documents
---
