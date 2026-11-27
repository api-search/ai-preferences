---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, overload, reverse engineer or resell the service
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
    llms_txt_url: https://reviewpaper.ai/llms.txt
    x-probed: https://reviewpaper.ai
  train_ai:
    stance: prohibited
    text: We don't use your papers to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: reviewpaper-ai
provenance_date: '2026-11-10'
provider_name: reviewpaper-ai
provider_slug: reviewpaper-ai
slug: reviewpaper-ai-ai-preferences
source_date: '2026-11-10'
source_filename: reviewpaper-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://reviewpaper.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: reviewpaper-ai\naid: reviewpaper-ai\nurl: https://reviewpaper.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't use your papers to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, overload, reverse engineer or resell the service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://reviewpaper.ai/llms.txt\n\
  \  x-probed: https://reviewpaper.ai\n"
source_yaml_url: https://artifacts.apis.io/reviewpaper-ai/ai-preferences/reviewpaper-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from reviewpaper-ai's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Peer Review
- Academic
- Natural Language Processing
- Research Tools
---
