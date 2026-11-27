---
claim_count: 3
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
    text: The Service includes Rive’s machine learning and artificial intelligence features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://rive.app/llms.txt
    x-probed: https://rive.app
  train_ai:
    stance: conditional
    text: Rive may retain and analyze Inputs in anonymized and de-identified form (with all User Content and personally identifiable information removed) for the purpose of improving, developing, and enhancing the Service
  train_genai:
    stance: prohibited
    text: Rive will not use User Content or data included in Inputs or Outputs to train the LLMs that power the AI Features
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rive
provenance_date: '2026-11-10'
provider_name: Rive
provider_slug: rive
slug: rive-ai-preferences
source_date: '2026-11-10'
source_filename: rive-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rive.app/docs/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rive\naid: rive\nurl: https://rive.app/docs/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Rive may retain and analyze Inputs in anonymized and de-identified form (with all User Content and personally\n    identifiable information removed) for the purpose of improving, developing, and enhancing the Service\ntrain_genai:\n  stance: prohibited\n  text: Rive will not use User Content or data included in Inputs or Outputs to train the LLMs that power the AI\n    Features\nai_use:\n  stance: allowed\n  text: The Service includes Rive’s machine learning and artificial\
  \ intelligence features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://rive.app/llms.txt\n  x-probed: https://rive.app\n"
source_yaml_url: https://artifacts.apis.io/rive/ai-preferences/rive-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Rive's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Graphics
- Animation
- Design
- Interactive
- Runtime
- Vector Graphics
- Game Development
- Rendering
- SDK
- WebAssembly
- State Machine
---
