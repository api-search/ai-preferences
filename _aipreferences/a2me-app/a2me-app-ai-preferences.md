---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use bots or automated tools
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: A2Me uses AI to generate biographies, story chapters, captions, summaries and the KAI assistant from content your family provides, and to screen uploads for safety.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://a2me.app/llms.txt
    x-probed: https://a2me.app
  train_ai:
    stance: prohibited
    text: We will not sell your content, use it in advertising, use your name, likeness or voice to promote A2Me without your separate written permission, or use your content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: A2Me
provenance_date: '2026-11-09'
provider_name: A2Me
provider_slug: a2me-app
slug: a2me-app-ai-preferences
source_date: '2026-11-09'
source_filename: a2me-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://a2me.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: A2Me\naid: a2me-app\nurl: https://a2me.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will not sell your content, use it in advertising, use your name, likeness or voice to promote A2Me without\n    your separate written permission, or use your content to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: A2Me uses AI to generate biographies, story chapters, captions, summaries and the KAI assistant from content\n    your family provides, and to screen uploads for safety.\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: use bots or automated tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://a2me.app/llms.txt\n  x-probed: https://a2me.app\n"
source_yaml_url: https://artifacts.apis.io/a2me-app/ai-preferences/a2me-app-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from A2Me's own page on 2026-11-09.
synthetic: false
tags:
- Family
- Social
- Legacy
- Photo Sharing
- Mobile App
---
