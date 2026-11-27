---
api_specs:
- filename: ccpedia-xyz-openapi.yml
  format: yaml
  label: CCPEDIA REST API
  slug: ccpedia-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ccpedia-xyz/openapi/ccpedia-xyz-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Hammer the site or its API with scrapers, bots, or scripted bulk queries.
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
    llms_txt_url: https://ccpedia.xyz/llms.txt
    x-probed: https://ccpedia.xyz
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
name: CCPEDIA
provenance_date: '2026-11-09'
provider_name: CCPEDIA
provider_slug: ccpedia-xyz
slug: ccpedia-xyz-ai-preferences
source_date: '2026-11-09'
source_filename: ccpedia-xyz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ccpedia.xyz/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CCPEDIA\naid: ccpedia-xyz\nurl: https://ccpedia.xyz/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Hammer the site or its API with scrapers, bots, or scripted bulk queries.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ccpedia.xyz/llms.txt\n  x-probed: https://ccpedia.xyz\n"
source_yaml_url: https://artifacts.apis.io/ccpedia-xyz/ai-preferences/ccpedia-xyz-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CCPEDIA's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Blockchain
- Knowledge Hub
- Canton Network
- Open Data
---
