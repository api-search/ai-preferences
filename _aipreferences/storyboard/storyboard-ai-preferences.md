---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated scripts to collect information from or otherwise interact with the Services;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Storyboard utilizes artificial intelligence (“AI”) technologies within its services to enhance the user experience.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://storyboard.com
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
name: Storyboard
provenance_date: '2026-11-10'
provider_name: Storyboard
provider_slug: storyboard
slug: storyboard-ai-preferences
source_date: '2026-11-10'
source_filename: storyboard-ai-preferences.yml
source_heading: AI Preferences
source_page: https://storyboard.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Storyboard\naid: storyboard\nurl: https://storyboard.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Storyboard utilizes artificial intelligence (“AI”) technologies within its services to enhance the user\n    experience.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated scripts to collect information from or otherwise interact with the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://storyboard.com\n"
source_yaml_url: https://artifacts.apis.io/storyboard/ai-preferences/storyboard-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Storyboard's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fleet Operations
- Artificial Intelligence
- Voice
- Trucking
- Logistics
- Driver Safety
- Compliance
---
