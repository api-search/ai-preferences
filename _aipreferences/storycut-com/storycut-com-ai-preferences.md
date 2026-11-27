---
claim_count: 2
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
    text: This includes processing your Content using AI providers and rendering infrastructure.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.storycut.com/llms.txt
    x-probed: https://www.storycut.com
  train_ai:
    stance: prohibited
    text: You may not resell access to the StoryCut website or app itself, share API keys outside your organisation, or use the API to collect data to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: StoryCut
provenance_date: '2026-11-10'
provider_name: StoryCut
provider_slug: storycut-com
slug: storycut-com-ai-preferences
source_date: '2026-11-10'
source_filename: storycut-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.storycut.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: StoryCut\naid: storycut-com\nurl: https://www.storycut.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not resell access to the StoryCut website or app itself, share API keys outside your organisation,\n    or use the API to collect data to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: This includes processing your Content using AI providers and rendering infrastructure.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n \
  \ text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.storycut.com/llms.txt\n  x-probed: https://www.storycut.com\n"
source_yaml_url: https://artifacts.apis.io/storycut-com/ai-preferences/storycut-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from StoryCut's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video
- Social Media
- Automation
---
