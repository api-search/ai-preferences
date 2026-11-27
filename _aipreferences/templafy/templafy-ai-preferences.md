---
api_specs:
- filename: templafy-datasourcefields-api-openapi.yml
  format: yaml
  label: Templafy DataSourceFields API
  slug: templafy-datasourcefields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-datasourcefields-api-openapi.yml
- filename: templafy-datasourceitemfields-api-openapi.yml
  format: yaml
  label: Templafy DataSourceItemFields API
  slug: templafy-datasourceitemfields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-datasourceitemfields-api-openapi.yml
- filename: templafy-datasourceitems-api-openapi.yml
  format: yaml
  label: Templafy DataSourceItems API
  slug: templafy-datasourceitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-datasourceitems-api-openapi.yml
- filename: templafy-documents-api-openapi.yml
  format: yaml
  label: Templafy Documents API
  slug: templafy-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-documents-api-openapi.yml
- filename: templafy-emailelements-api-openapi.yml
  format: yaml
  label: Templafy EmailElements API
  slug: templafy-emailelements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-emailelements-api-openapi.yml
- filename: templafy-folders-api-openapi.yml
  format: yaml
  label: Templafy Folders API
  slug: templafy-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-folders-api-openapi.yml
- filename: templafy-images-api-openapi.yml
  format: yaml
  label: Templafy Images API
  slug: templafy-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-images-api-openapi.yml
- filename: templafy-libraries-api-openapi.yml
  format: yaml
  label: Templafy Libraries API
  slug: templafy-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-libraries-api-openapi.yml
- filename: templafy-links-api-openapi.yml
  format: yaml
  label: Templafy Links API
  slug: templafy-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-links-api-openapi.yml
- filename: templafy-presentations-api-openapi.yml
  format: yaml
  label: Templafy Presentations API
  slug: templafy-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-presentations-api-openapi.yml
- filename: templafy-slideelements-api-openapi.yml
  format: yaml
  label: Templafy SlideElements API
  slug: templafy-slideelements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-slideelements-api-openapi.yml
- filename: templafy-slides-api-openapi.yml
  format: yaml
  label: Templafy Slides API
  slug: templafy-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-slides-api-openapi.yml
- filename: templafy-spaces-api-openapi.yml
  format: yaml
  label: Templafy Spaces API
  slug: templafy-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-spaces-api-openapi.yml
- filename: templafy-spreadsheets-api-openapi.yml
  format: yaml
  label: Templafy Spreadsheets API
  slug: templafy-spreadsheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-spreadsheets-api-openapi.yml
- filename: templafy-textelements-api-openapi.yml
  format: yaml
  label: Templafy TextElements API
  slug: templafy-textelements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-textelements-api-openapi.yml
- filename: templafy-pdfs-api-openapi.yml
  format: yaml
  label: Templafy Pdfs API
  slug: templafy-pdfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-pdfs-api-openapi.yml
- filename: templafy-data-sources-api-openapi.yml
  format: yaml
  label: Templafy Data Sources API
  slug: templafy-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-data-sources-api-openapi.yml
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
    stance: allowed
    text: Customer acknowledges that the Services may include integrated, assistive artificial intelligence or machine learning functionality (“AI Features”), not provided as standalone services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.templafy.com
  train_ai:
    stance: prohibited
    text: Templafy will not use Customer Data submitted to AI Features to train or fine-tune Templafy’s models or any third-party models made available by Templafy.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Templafy
provenance_date: '2026-11-10'
provider_name: Templafy
provider_slug: templafy
slug: templafy-ai-preferences
source_date: '2026-11-10'
source_filename: templafy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.templafy.com/home/legal/templafy-saas-agreement/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Templafy\naid: templafy\nurl: https://www.templafy.com/home/legal/templafy-saas-agreement/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Templafy will not use Customer Data submitted to AI Features to train or fine-tune Templafy’s models or\n    any third-party models made available by Templafy.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer acknowledges that the Services may include integrated, assistive artificial intelligence or machine\n    learning functionality (“AI Features”), not provided as standalone services.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.templafy.com\n"
source_yaml_url: https://artifacts.apis.io/templafy/ai-preferences/templafy-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Templafy's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Document Generation
- Templates
- Content Management
- Digital Asset Management
- Document Automation
- Productivity
- Enterprise
- Software-as-a-Service
---
