---
api_specs:
- filename: invoicexml-com-convert-api-openapi.yml
  format: yaml
  label: invoicexml-com Convert API
  slug: invoicexml-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-convert-api-openapi.yml
- filename: invoicexml-com-create-api-openapi.yml
  format: yaml
  label: invoicexml-com Create API
  slug: invoicexml-com-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-create-api-openapi.yml
- filename: invoicexml-com-embed-api-openapi.yml
  format: yaml
  label: invoicexml-com Embed API
  slug: invoicexml-com-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-embed-api-openapi.yml
- filename: invoicexml-com-extract-api-openapi.yml
  format: yaml
  label: invoicexml-com Extract API
  slug: invoicexml-com-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-extract-api-openapi.yml
- filename: invoicexml-com-home-api-openapi.yml
  format: yaml
  label: invoicexml-com Home API
  slug: invoicexml-com-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-home-api-openapi.yml
- filename: invoicexml-com-invoicexml-api-api-openapi.yml
  format: yaml
  label: invoicexml-com Invoice Xml.Api API
  slug: invoicexml-com-invoicexml-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-invoicexml-api-api-openapi.yml
- filename: invoicexml-com-me-api-openapi.yml
  format: yaml
  label: invoicexml-com Me API
  slug: invoicexml-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-me-api-openapi.yml
- filename: invoicexml-com-parse-api-openapi.yml
  format: yaml
  label: invoicexml-com Parse API
  slug: invoicexml-com-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-parse-api-openapi.yml
- filename: invoicexml-com-render-api-openapi.yml
  format: yaml
  label: invoicexml-com Render API
  slug: invoicexml-com-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-render-api-openapi.yml
- filename: invoicexml-com-transform-api-openapi.yml
  format: yaml
  label: invoicexml-com Transform API
  slug: invoicexml-com-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-transform-api-openapi.yml
- filename: invoicexml-com-validate-api-openapi.yml
  format: yaml
  label: invoicexml-com Validate API
  slug: invoicexml-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-validate-api-openapi.yml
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
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Features that read unstructured documents, such as plain PDF files, scans, and images, use artificial intelligence (AI), including machine-learning and large language models, to interpret them and derive structured invoice data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.invoicexml.com/llms.txt
    x-probed: https://www.invoicexml.com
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
name: invoicexml-com
provenance_date: '2026-11-09'
provider_name: invoicexml-com
provider_slug: invoicexml-com
slug: invoicexml-com-ai-preferences
source_date: '2026-11-09'
source_filename: invoicexml-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.invoicexml.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: invoicexml-com\naid: invoicexml-com\nurl: https://www.invoicexml.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Features that read unstructured documents, such as plain PDF files, scans, and images, use artificial intelligence\n    (AI), including machine-learning and large language models, to interpret them and derive structured invoice\n    data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.invoicexml.com/llms.txt\n  x-probed: https://www.invoicexml.com\n"
source_yaml_url: https://artifacts.apis.io/invoicexml-com/ai-preferences/invoicexml-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from invoicexml-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Invoicing
- Finance
- Compliance
- European Standards
---
