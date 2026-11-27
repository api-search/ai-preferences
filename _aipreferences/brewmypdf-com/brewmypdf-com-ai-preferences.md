---
api_specs:
- filename: brewmypdf-com-openapi-generated.yml
  format: yaml
  label: BrewMyPDF API
  slug: brewmypdf-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewmypdf-com/openapi/_ae-authored/brewmypdf-com-openapi-generated.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://brewmypdf.com/llms.txt
    x-probed: https://brewmypdf.com
  train_ai:
    stance: prohibited
    text: We do not use Your Content to train models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BrewMyPDF
provenance_date: '2026-11-09'
provider_name: BrewMyPDF
provider_slug: brewmypdf-com
slug: brewmypdf-com-ai-preferences
source_date: '2026-11-09'
source_filename: brewmypdf-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://brewmypdf.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BrewMyPDF\naid: brewmypdf-com\nurl: https://brewmypdf.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Your Content to train models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://brewmypdf.com/llms.txt\n  x-probed: https://brewmypdf.com\n"
source_yaml_url: https://artifacts.apis.io/brewmypdf-com/ai-preferences/brewmypdf-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from BrewMyPDF's own page on 2026-11-09.
synthetic: false
tags:
- PDF Generation
- Visual Editor
- Templates
- MCP
- Embeddings
---
