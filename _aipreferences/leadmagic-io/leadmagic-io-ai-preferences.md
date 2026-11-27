---
api_specs:
- filename: leadmagic-io-ads-data-api-openapi.yml
  format: yaml
  label: leadmagic-io Ads Data API
  slug: leadmagic-io-ads-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadmagic-io/openapi/leadmagic-io-ads-data-api-openapi.yml
- filename: leadmagic-io-analytics-api-openapi.yml
  format: yaml
  label: leadmagic-io Analytics API
  slug: leadmagic-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadmagic-io/openapi/leadmagic-io-analytics-api-openapi.yml
- filename: leadmagic-io-batch-api-openapi.yml
  format: yaml
  label: leadmagic-io Batch API
  slug: leadmagic-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadmagic-io/openapi/leadmagic-io-batch-api-openapi.yml
- filename: leadmagic-io-bulk-jobs-api-openapi.yml
  format: yaml
  label: leadmagic-io Bulk Jobs API
  slug: leadmagic-io-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadmagic-io/openapi/leadmagic-io-bulk-jobs-api-openapi.yml
- filename: leadmagic-io-company-data-api-openapi.yml
  format: yaml
  label: leadmagic-io Company Data API
  slug: leadmagic-io-company-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadmagic-io/openapi/leadmagic-io-company-data-api-openapi.yml
- filename: leadmagic-io-cost-control-api-openapi.yml
  format: yaml
  label: leadmagic-io Cost Control API
  slug: leadmagic-io-cost-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadmagic-io/openapi/leadmagic-io-cost-control-api-openapi.yml
- filename: leadmagic-io-credits-api-openapi.yml
  format: yaml
  label: leadmagic-io Credits API
  slug: leadmagic-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadmagic-io/openapi/leadmagic-io-credits-api-openapi.yml
- filename: leadmagic-io-jobs-data-api-openapi.yml
  format: yaml
  label: leadmagic-io Jobs Data API
  slug: leadmagic-io-jobs-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadmagic-io/openapi/leadmagic-io-jobs-data-api-openapi.yml
- filename: leadmagic-io-people-enrichment-api-openapi.yml
  format: yaml
  label: leadmagic-io People Enrichment API
  slug: leadmagic-io-people-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadmagic-io/openapi/leadmagic-io-people-enrichment-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scraping, crawling, harvesting, bulk-downloading, or using automated methods to access, copy, or collect data from our Services, Site, APIs, or databases beyond your authorized API or in-product use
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
    ai_txt_url: https://leadmagic.io/ai.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://leadmagic.io/llms.txt
    x-probed: https://leadmagic.io
  train_ai:
    stance: prohibited
    text: Train, fine-tune, or improve machine-learning models using LeadMagic Data or API outputs, except for models used solely inside your organization that do not create a competing contact database or substitute for the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: leadmagic-io
provenance_date: '2026-11-09'
provider_name: leadmagic-io
provider_slug: leadmagic-io
slug: leadmagic-io-ai-preferences
source_date: '2026-11-09'
source_filename: leadmagic-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://leadmagic.io/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: leadmagic-io\naid: leadmagic-io\nurl: https://leadmagic.io/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Train, fine-tune, or improve machine-learning models using LeadMagic Data or API outputs, except for models\n    used solely inside your organization that do not create a competing contact database or substitute for the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scraping, crawling, harvesting, bulk-downloading,\
  \ or using automated methods to access, copy, or collect\n    data from our Services, Site, APIs, or databases beyond your authorized API or in-product use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: https://leadmagic.io/ai.txt\n  llms_txt_url: https://leadmagic.io/llms.txt\n  x-probed: https://leadmagic.io\n"
source_yaml_url: https://artifacts.apis.io/leadmagic-io/ai-preferences/leadmagic-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from leadmagic-io's own page on 2026-11-09.
synthetic: false
tags:
- B2B
- Data Enrichment
- Lead Generation
- Email Verification
- Company Intelligence
---
