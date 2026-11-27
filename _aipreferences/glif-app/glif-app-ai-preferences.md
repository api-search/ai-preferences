---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use manual or automated means to trawl, mine, scrape, frame, or mirror the Service or Content;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: By submitting Your Content as inputs for processing by generative AI, you consent to us passing Your Content to such Third-Party Services to fulfill the request.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://glif.app/llms.txt
    x-probed: https://www.glif.app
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
name: Glif
provenance_date: '2026-11-09'
provider_name: Glif
provider_slug: glif-app
slug: glif-app-ai-preferences
source_date: '2026-11-09'
source_filename: glif-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://glif.app/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Glif\naid: glif-app\nurl: https://glif.app/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: By submitting Your Content as inputs for processing by generative AI, you consent to us passing Your Content\n    to such Third-Party Services to fulfill the request.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use manual or automated means to trawl, mine, scrape, frame, or mirror the Service or Content;\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://glif.app/llms.txt\n  x-probed: https://www.glif.app\n"
source_yaml_url: https://artifacts.apis.io/glif-app/ai-preferences/glif-app-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Glif's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- No-Code
- Workflows
- Creative AI
- Generative AI
- Video Generation
- Image Generation
- ComfyUI
- MCP
- LLM Apps
- A2A
---
