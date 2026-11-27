---
api_specs:
- filename: sfxmint-com-generation-api-openapi.yml
  format: yaml
  label: SFXMint Generation API
  slug: sfxmint-com-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfxmint-com/openapi/sfxmint-com-generation-api-openapi.yml
- filename: sfxmint-com-library-api-openapi.yml
  format: yaml
  label: SFXMint Library API
  slug: sfxmint-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfxmint-com/openapi/sfxmint-com-library-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We may rate-limit requests to keep the service available for everyone.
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
    llms_txt_url: https://sfxmint.com/llms.txt
    x-probed: https://sfxmint.com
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
name: SFXMint
provenance_date: '2026-11-10'
provider_name: SFXMint
provider_slug: sfxmint-com
slug: sfxmint-com-ai-preferences
source_date: '2026-11-10'
source_filename: sfxmint-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sfxmint.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SFXMint\naid: sfxmint-com\nurl: https://sfxmint.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We may rate-limit requests to keep the service available for everyone.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://sfxmint.com/llms.txt\n  x-probed: https://sfxmint.com\n"
source_yaml_url: https://artifacts.apis.io/sfxmint-com/ai-preferences/sfxmint-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from SFXMint's own page on 2026-11-10.
synthetic: false
tags:
- Sound Effects
- CC0
- AI Studio
- Games
- Free
---
