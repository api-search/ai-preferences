---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems (scrapers, bots, headless browsers) to access the Service beyond what we publicly allow, or to exceed any rate limits, free-tier quota, or Pro feature limit
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The inputs you provide (images and prompts) are transmitted to the AI provider for inference and stored as described in our Privacy Policy
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.appscreenstudio.com/llms.txt
    x-probed: https://appscreenstudio.com
  train_ai:
    stance: prohibited
    text: We do not use your private AI outputs to train our own AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AppScreenStudio
provenance_date: '2026-11-09'
provider_name: AppScreenStudio
provider_slug: appscreenstudio-com
slug: appscreenstudio-com-ai-preferences
source_date: '2026-11-09'
source_filename: appscreenstudio-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.appscreenstudio.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AppScreenStudio\naid: appscreenstudio-com\nurl: https://www.appscreenstudio.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your private AI outputs to train our own AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The inputs you provide (images and prompts) are transmitted to the AI provider for inference and stored\n    as described in our Privacy Policy\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems (scrapers, bots, headless browsers) to\
  \ access the Service beyond what we publicly\n    allow, or to exceed any rate limits, free-tier quota, or Pro feature limit\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.appscreenstudio.com/llms.txt\n  x-probed: https://appscreenstudio.com\n"
source_yaml_url: https://artifacts.apis.io/appscreenstudio-com/ai-preferences/appscreenstudio-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AppScreenStudio's own page on 2026-11-09.
synthetic: false
tags:
- App Screen Studio
- Screenshot Generator
- Mobile Development
- AI Integration
---
