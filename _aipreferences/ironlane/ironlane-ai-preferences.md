---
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
    stance: conditional
    text: the Customer may be granted access to, integration with or queries turning upon certain AI Systems and GPAI. The Customer expressly acknowledges that such access is provided purely as an operational convenience
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://ironlane.ai/llms.txt
    x-probed: https://ironlane.ai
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
name: Ironlane
provenance_date: '2026-11-09'
provider_name: Ironlane
provider_slug: ironlane
slug: ironlane-ai-preferences
source_date: '2026-11-09'
source_filename: ironlane-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ironlane.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ironlane\naid: ironlane\nurl: https://ironlane.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: the Customer may be granted access to, integration with or queries turning upon certain AI Systems and GPAI.\n    The Customer expressly acknowledges that such access is provided purely as an operational convenience\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://ironlane.ai/llms.txt\n  x-probed: https://ironlane.ai\n"
source_yaml_url: https://artifacts.apis.io/ironlane/ai-preferences/ironlane-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Ironlane's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Inference
- Routing
- Platform
---
