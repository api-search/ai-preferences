---
claim_count: 6
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Programmatic and automated access through those interfaces, including by scripts and automated systems you or your end users operate, is an intended use of the Services and is permitted.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: allowed
    text: Runware provides services that allow users to generate digital content through AI-driven tools.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://runware.ai/llms.txt
    x-probed: https://runware.ai
  train_ai:
    stance: prohibited
    text: Runware will not use your Training Data or Trained Models to train, fine-tune, or develop Runware's own models or those of any third party.
  train_genai:
    stance: prohibited
    text: Runware will not use your Customer Material to train, fine-tune or develop Runware's own models or services or those of any third party.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Runware
provenance_date: '2026-11-10'
provider_name: Runware
provider_slug: runware
slug: runware-ai-preferences
source_date: '2026-11-10'
source_filename: runware-ai-preferences.yml
source_heading: AI Preferences
source_page: https://runware.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Runware\naid: runware\nurl: https://runware.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Runware will not use your Training Data or Trained Models to train, fine-tune, or develop Runware's own\n    models or those of any third party.\ntrain_genai:\n  stance: prohibited\n  text: Runware will not use your Customer Material to train, fine-tune or develop Runware's own models or services\n    or those of any third party.\nai_use:\n  stance: allowed\n  text: Runware provides services that allow users to generate digital content through AI-driven tools.\nagent_onboarding:\n\
  \  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: conditional\n  text: Programmatic and automated access through those interfaces, including by scripts and automated systems you\n    or your end users operate, is an intended use of the Services and is permitted.\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://runware.ai/llms.txt\n  x-probed: https://runware.ai\n"
source_yaml_url: https://artifacts.apis.io/runware/ai-preferences/runware-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 6 quoted statements, read from Runware's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Inference
- Image Generation
- Video Generation
- Audio Generation
- Text Generation
- 3D Generation
- Generative AI
- Models
- Developer Tools
---
