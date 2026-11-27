---
api_specs:
- filename: kargo-public-graphql.postman_collection.json
  format: json
  label: Kargo Public GraphQL API
  slug: kargo-public-graphql-api
  spec_type: Postman
  url: https://artifacts.apis.io/kargo-ai/postman/kargo-public-graphql.postman_collection.json
- filename: kargo-ai-documents-api-openapi.yml
  format: yaml
  label: Kargo Documents API
  slug: kargo-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kargo-ai/openapi/kargo-ai-documents-api-openapi.yml
- filename: kargo-ai-sku-master-api-openapi.yml
  format: yaml
  label: Kargo SKU Master API
  slug: kargo-ai-sku-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kargo-ai/openapi/kargo-ai-sku-master-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to access our Services in a manner that sends more request messages to the Kargo servers than a human can reasonably produce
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
    llms_txt_url: null
    x-probed: https://www.kargo.ai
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
name: Kargo
provenance_date: '2026-11-09'
provider_name: Kargo
provider_slug: kargo-ai
slug: kargo-ai-ai-preferences
source_date: '2026-11-09'
source_filename: kargo-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kargo.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kargo\naid: kargo-ai\nurl: https://www.kargo.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to\n    access our Services in a manner that sends more request messages to the Kargo servers than a human can reasonably\n    produce\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.kargo.ai\n"
source_yaml_url: https://artifacts.apis.io/kargo-ai/ai-preferences/kargo-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Kargo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Logistics
- Supply Chain
- Warehouse
- Computer Vision
- Artificial Intelligence
- Shipping
- Inventory
- Industrial Automation
- Freight
- GraphQL
- Webhook
---
