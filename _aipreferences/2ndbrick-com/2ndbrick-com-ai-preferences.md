---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Connecting an assistant authorizes the supported operations for your own account, including spending existing credits when you request a design or revision.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: You complete payment yourself through the provided checkout; the assistant cannot pay on your behalf.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://2ndbrick.com/llms.txt
    x-probed: https://2ndbrick.com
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
name: 2nd Brick
provenance_date: '2026-11-09'
provider_name: 2nd Brick
provider_slug: 2ndbrick-com
slug: 2ndbrick-com-ai-preferences
source_date: '2026-11-09'
source_filename: 2ndbrick-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://2ndbrick.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 2nd Brick\naid: 2ndbrick-com\nurl: https://2ndbrick.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Connecting an assistant authorizes the supported operations for your own account, including spending existing\n    credits when you request a design or revision.\nagent_purchases:\n  stance: prohibited\n  text: You complete payment yourself through the provided checkout; the assistant cannot\
  \ pay on your behalf.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://2ndbrick.com/llms.txt\n  x-probed: https://2ndbrick.com\n"
source_yaml_url: https://artifacts.apis.io/2ndbrick-com/ai-preferences/2ndbrick-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from 2nd Brick's own page on 2026-11-09.
synthetic: false
tags:
- Custom
- LEGO
- Design
- E-Commerce
- Artificial Intelligence
---
