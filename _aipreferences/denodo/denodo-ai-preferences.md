---
api_specs:
- filename: rest_api
  format: yaml
  label: Denodo Data Catalog REST API
  slug: data-catalog-api
  spec_type: OpenAPI
  url: https://community.denodo.com/docs/html/browse/9.0/en/vdp/data_catalog/appendix/rest_api/rest_api
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: or to perform any automated searches of Denodo’s systems, including using automated “bots” or other scripts or web scraping technologies, without the permission of Denodo.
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
    llms_txt_url: https://www.denodo.com/llms.txt
    x-probed: https://www.denodo.com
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
name: Denodo
provenance_date: '2026-11-09'
provider_name: Denodo
provider_slug: denodo
slug: denodo-ai-preferences
source_date: '2026-11-09'
source_filename: denodo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.denodo.com/en/terms-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Denodo\naid: denodo\nurl: https://www.denodo.com/en/terms-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: or to perform any automated searches of Denodo’s systems, including using automated “bots” or other scripts\n    or web scraping technologies, without the permission of Denodo.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.denodo.com/llms.txt\n  x-probed: https://www.denodo.com\n"
source_yaml_url: https://artifacts.apis.io/denodo/ai-preferences/denodo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Denodo's own page on 2026-11-09.
synthetic: false
tags:
- Data Catalog
- Data Fabric
- Data Mesh
- Data Virtualization
- GraphQL
- Logical Data Warehouse
- OData
- REST
- Scheduler
- Solution Manager
---
