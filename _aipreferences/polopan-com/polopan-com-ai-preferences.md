---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (c) use automated scrapers, bots, spiders, or data mining tools to extract catalog data or vectors
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: This processing occurs strictly pursuant to your informed consent and is governed by our Privacy Policy.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://polopan.com/llms.txt
    x-probed: https://polopan.com
  train_ai:
    stance: conditional
    text: (e) use our Service to train competing machine learning models or commercial services without our prior written authorization.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: polopan-com
provenance_date: '2026-11-10'
provider_name: polopan-com
provider_slug: polopan-com
slug: polopan-com-ai-preferences
source_date: '2026-11-10'
source_filename: polopan-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://polopan.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: polopan-com\naid: polopan-com\nurl: https://polopan.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: (e) use our Service to train competing machine learning models or commercial services without our prior\n    written authorization.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: This processing occurs strictly pursuant to your informed consent and is governed by our Privacy Policy.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (c) use automated scrapers, bots, spiders, or data\
  \ mining tools to extract catalog data or vectors\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://polopan.com/llms.txt\n  x-probed: https://polopan.com\n"
source_yaml_url: https://artifacts.apis.io/polopan-com/ai-preferences/polopan-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from polopan-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Fashion
- Personal Stylist
- E-Commerce
---
