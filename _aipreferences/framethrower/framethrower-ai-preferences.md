---
api_specs:
- filename: framethrower-discovery-api-openapi.yml
  format: yaml
  label: FrameThrower Discovery API
  slug: framethrower-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/framethrower/openapi/framethrower-discovery-api-openapi.yml
- filename: framethrower-films-api-openapi.yml
  format: yaml
  label: FrameThrower Films API
  slug: framethrower-films-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/framethrower/openapi/framethrower-films-api-openapi.yml
- filename: framethrower-frames-api-openapi.yml
  format: yaml
  label: FrameThrower Frames API
  slug: framethrower-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/framethrower/openapi/framethrower-frames-api-openapi.yml
- filename: framethrower-search-api-openapi.yml
  format: yaml
  label: FrameThrower Search API
  slug: framethrower-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/framethrower/openapi/framethrower-search-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Build or operate any pipeline, integration, bot, or product that supplies frames to any AI System on behalf of others
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Using a frame you are working with as a structural or visual reference in your own creative work — including img2img, style reference, or ControlNet-style conditioning on depth, pose, or lineart — is not prohibited by these Terms, provided it is done from your own signed-in account, for your own work, and within the limits above.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://framethrower.ai/llms.txt
    x-probed: https://framethrower.ai
  train_ai:
    stance: prohibited
    text: Use any frame as training or fine-tuning data for any AI System, or contribute one to a dataset, corpus, or embedding store used for that purpose.
  train_genai:
    stance: prohibited
    text: Use any frame as training or fine-tuning data for any AI System, or contribute one to a dataset, corpus, or embedding store used for that purpose.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: FrameThrower
provenance_date: '2026-11-09'
provider_name: FrameThrower
provider_slug: framethrower
slug: framethrower-ai-preferences
source_date: '2026-11-09'
source_filename: framethrower-ai-preferences.yml
source_heading: AI Preferences
source_page: https://framethrower.ai/legal/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FrameThrower\naid: framethrower\nurl: https://framethrower.ai/legal/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any frame as training or fine-tuning data for any AI System, or contribute one to a dataset, corpus,\n    or embedding store used for that purpose.\ntrain_genai:\n  stance: prohibited\n  text: Use any frame as training or fine-tuning data for any AI System, or contribute one to a dataset, corpus,\n    or embedding store used for that purpose.\nai_use:\n  stance: conditional\n  text: Using a frame you are working with as a structural or visual reference in your own\
  \ creative work — including\n    img2img, style reference, or ControlNet-style conditioning on depth, pose, or lineart — is not prohibited by\n    these Terms, provided it is done from your own signed-in account, for your own work, and within the limits above.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Build or operate any pipeline, integration, bot, or product that supplies frames to any AI System on behalf\n    of others\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://framethrower.ai/llms.txt\n  x-probed: https://framethrower.ai\n"
source_yaml_url: https://artifacts.apis.io/framethrower/ai-preferences/framethrower-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from FrameThrower's own page on 2026-11-09.
synthetic: false
tags:
- Film
- Cinematography
- Visual Reference
- Image Search
- Media
- Creative Tools
- MCP
- Agent-Native
---
