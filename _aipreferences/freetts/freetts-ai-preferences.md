---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated scraping of the web interface without permission is not allowed.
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
    llms_txt_url: https://freetts.org/llms.txt
    x-probed: https://www.freetts.org
  train_ai:
    stance: prohibited
    text: Generating audio for the purpose of training other AI or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: FreeTTS
provenance_date: '2026-11-09'
provider_name: FreeTTS
provider_slug: freetts
slug: freetts-ai-preferences
source_date: '2026-11-09'
source_filename: freetts-ai-preferences.yml
source_heading: AI Preferences
source_page: https://freetts.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FreeTTS\naid: freetts\nurl: https://freetts.org/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Generating audio for the purpose of training other AI or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated scraping of the web interface without permission is not allowed.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://freetts.org/llms.txt\n  x-probed: https://www.freetts.org\n"
source_yaml_url: https://artifacts.apis.io/freetts/ai-preferences/freetts-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from FreeTTS's own page on 2026-11-09.
synthetic: false
tags:
- Text-to-Speech
- Speech Synthesis
- AI-voice
- Audio
- Media
- Accessibility
- Speech-to-Text
- Content Creation
- Developer Tools
---
