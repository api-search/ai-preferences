---
api_specs:
- filename: ocrolus-book-commands-api-openapi.yml
  format: yaml
  label: Ocrolus Book Commands API
  slug: ocrolus-book-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-book-commands-api-openapi.yml
- filename: ocrolus-book-queries-api-openapi.yml
  format: yaml
  label: Ocrolus Book Queries API
  slug: ocrolus-book-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-book-queries-api-openapi.yml
- filename: ocrolus-business-history-api-openapi.yml
  format: yaml
  label: Ocrolus Business history API
  slug: ocrolus-business-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-business-history-api-openapi.yml
- filename: ocrolus-business-verification-deprecated-api-openapi.yml
  format: yaml
  label: Ocrolus Business Verification (Deprecated) API
  slug: ocrolus-business-verification-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-business-verification-deprecated-api-openapi.yml
- filename: ocrolus-capture-api-openapi.yml
  format: yaml
  label: Ocrolus Capture API
  slug: ocrolus-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-capture-api-openapi.yml
- filename: ocrolus-cash-flow-analytics-api-openapi.yml
  format: yaml
  label: Ocrolus Cash Flow Analytics API
  slug: ocrolus-cash-flow-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-cash-flow-analytics-api-openapi.yml
- filename: ocrolus-detect-api-openapi.yml
  format: yaml
  label: Ocrolus Detect API
  slug: ocrolus-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-detect-api-openapi.yml
- filename: ocrolus-encore-api-openapi.yml
  format: yaml
  label: Ocrolus Encore API
  slug: ocrolus-encore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-encore-api-openapi.yml
- filename: ocrolus-file-uploads-api-openapi.yml
  format: yaml
  label: Ocrolus File Uploads API
  slug: ocrolus-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-file-uploads-api-openapi.yml
- filename: ocrolus-income-api-openapi.yml
  format: yaml
  label: Ocrolus Income API
  slug: ocrolus-income-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-income-api-openapi.yml
- filename: ocrolus-legacy-cash-flow-analytics-deprecated-api-openapi.yml
  format: yaml
  label: Ocrolus Legacy Cash Flow Analytics (Deprecated) API
  slug: ocrolus-legacy-cash-flow-analytics-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-legacy-cash-flow-analytics-deprecated-api-openapi.yml
- filename: ocrolus-org-level-webhooks-api-openapi.yml
  format: yaml
  label: Ocrolus Org Level Webhooks API
  slug: ocrolus-org-level-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-org-level-webhooks-api-openapi.yml
- filename: ocrolus-tag-management-api-openapi.yml
  format: yaml
  label: Ocrolus Tag Management API
  slug: ocrolus-tag-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-tag-management-api-openapi.yml
- filename: ocrolus-user-management-api-openapi.yml
  format: yaml
  label: Ocrolus User management API
  slug: ocrolus-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-user-management-api-openapi.yml
- filename: ocrolus-webhooks-api-openapi.yml
  format: yaml
  label: Ocrolus Webhooks API
  slug: ocrolus-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-webhooks-api-openapi.yml
- filename: ocrolus-oauth-api-openapi.yml
  format: yaml
  label: Ocrolus OAUTH API
  slug: ocrolus-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-oauth-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use scrapers, robots, or other data gathering devices not provided by Ocrolus on or through the Services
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
    llms_txt_url: https://www.ocrolus.com/llms.txt
    x-probed: https://ocrolus.com
  train_ai:
    stance: prohibited
    text: access or use the Services, or any data, content, or materials obtained through the Services, (i) to build, improve, train, or assist in developing a product or service that competes with any Ocrolus product or service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ocrolus
provenance_date: '2026-11-10'
provider_name: Ocrolus
provider_slug: ocrolus
slug: ocrolus-ai-preferences
source_date: '2026-11-10'
source_filename: ocrolus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.ocrolus.com/legal/terms-of-use-88ee7151
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ocrolus\naid: ocrolus\nurl: https://legal.ocrolus.com/legal/terms-of-use-88ee7151\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: access or use the Services, or any data, content, or materials obtained through the Services, (i) to build,\n    improve, train, or assist in developing a product or service that competes with any Ocrolus product or service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use scrapers, robots, or other data gathering devices\
  \ not provided by Ocrolus on or through the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.ocrolus.com/llms.txt\n  x-probed: https://ocrolus.com\n"
source_yaml_url: https://artifacts.apis.io/ocrolus/ai-preferences/ocrolus-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Ocrolus's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Document Automation
- Lending
- Underwriting
- OCR
- Fraud Prevention
- Income Verification
- Bank Statement Analysis
- Mortgage
- Machine Learning
- Cash Flow Analytics
---
