---
api_specs:
- filename: tensormesh-openapi-generated.yml
  format: yaml
  label: TensorMesh API
  slug: tensormesh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensormesh/openapi/_ae-authored/tensormesh-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl, harvest or use automated means to access or extract Content or data from the Site (other than standard indexing by public search engines)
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
    llms_txt_url: https://tensormesh.ai/llms.txt
    x-probed: https://tensormesh.ai
  train_ai:
    stance: prohibited
    text: or use any Content or data from the Site to develop or train any artificial intelligence or machine learning model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TensorMesh
provenance_date: '2026-11-10'
provider_name: TensorMesh
provider_slug: tensormesh
slug: tensormesh-ai-preferences
source_date: '2026-11-10'
source_filename: tensormesh-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tensormesh.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TensorMesh\naid: tensormesh\nurl: https://tensormesh.ai/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: or use any Content or data from the Site to develop or train any artificial intelligence or machine learning\n    model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl, harvest or use automated means to access or extract Content or data from the Site (other\n    than standard indexing by public search engines)\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://tensormesh.ai/llms.txt\n  x-probed: https://tensormesh.ai\n"
source_yaml_url: https://artifacts.apis.io/tensormesh/ai-preferences/tensormesh-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from TensorMesh's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Data Processing
- Cloud Platform
- Machine Learning
---
