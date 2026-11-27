---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated scripts, bots, or scrapers (using the AI Assistant Tool as described in section 4.1 is allowed)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may use our Family Trip Budget tool through a supported AI assistant, such as Claude or ChatGPT, to plan your own trips.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.endlesstravelplans.com/llms.txt
    x-probed: https://endlesstravelplans.com
  train_ai:
    stance: prohibited
    text: Do not use the results to train or improve an AI model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Endless Travel Plans
provenance_date: '2026-11-09'
provider_name: Endless Travel Plans
provider_slug: endlesstravelplans-com
slug: endlesstravelplans-com-ai-preferences
source_date: '2026-11-09'
source_filename: endlesstravelplans-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.endlesstravelplans.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Endless Travel Plans\naid: endlesstravelplans-com\nurl: https://www.endlesstravelplans.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Do not use the results to train or improve an AI model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may use our Family Trip Budget tool through a supported AI assistant, such as Claude or ChatGPT, to\n    plan your own trips.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated scripts, bots, or scrapers (using the AI Assistant Tool as\
  \ described in section 4.1 is allowed)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.endlesstravelplans.com/llms.txt\n  x-probed: https://endlesstravelplans.com\n"
source_yaml_url: https://artifacts.apis.io/endlesstravelplans-com/ai-preferences/endlesstravelplans-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Endless Travel Plans's own page on 2026-11-09.
synthetic: false
tags:
- Travel
- Family
- Vacation
- Planning
- Tools
- Guides
---
