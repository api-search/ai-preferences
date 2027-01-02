---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: automated access outside the authenticated MCP server and Pro API;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: including to send it to the AI providers and other service providers that run the features you use (section 7).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://animatedwebs.com/llms.txt
    x-probed: https://animatedwebs.com
  train_ai:
    stance: prohibited
    text: or use them to train, fine-tune or evaluate AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AnimatedWebs
provenance_date: '2026-11-09'
provider_name: AnimatedWebs
provider_slug: animatedwebs-com
slug: animatedwebs-com-ai-preferences
source_date: '2026-11-09'
source_filename: animatedwebs-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://animatedwebs.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AnimatedWebs\naid: animatedwebs-com\nurl: https://animatedwebs.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: or use them to train, fine-tune or evaluate AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: including to send it to the AI providers and other service providers that run the features you use (section\n    7).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: automated access outside the authenticated MCP server and Pro API;\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://animatedwebs.com/llms.txt\n  x-probed: https://animatedwebs.com\n"
source_yaml_url: https://artifacts.apis.io/animatedwebs-com/ai-preferences/animatedwebs-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AnimatedWebs's own page on 2026-11-09.
synthetic: false
tags:
- Animated Webs
- Web Templates
- Animation
- Artificial Intelligence
- ThreeJS
- Motion Graphics
---
