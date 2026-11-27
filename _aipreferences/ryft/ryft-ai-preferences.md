---
api_specs:
- filename: ryft-ingest-api-openapi.yml
  format: yaml
  label: Ryft Ingest API
  slug: ryft-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ryft/openapi/ryft-ingest-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Website via automated means (including "crawlers" and "spiders")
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
    llms_txt_url: https://www.ryft.io/llms.txt
    x-probed: https://www.ryft.io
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
name: Ryft
provenance_date: '2026-11-10'
provider_name: Ryft
provider_slug: ryft
slug: ryft-ai-preferences
source_date: '2026-11-10'
source_filename: ryft-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ryft.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ryft\naid: ryft\nurl: https://www.ryft.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Website via automated means (including \"crawlers\" and \"spiders\")\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.ryft.io/llms.txt\n  x-probed: https://www.ryft.io\n"
source_yaml_url: https://artifacts.apis.io/ryft/ai-preferences/ryft-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ryft's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Data Lake
- Lakehouse
- Apache Iceberg
- Data Management
- Analytics
- Query Optimization
- Artificial Intelligence
- MCP
---
