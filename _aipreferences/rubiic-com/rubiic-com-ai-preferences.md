---
claim_count: 3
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
    text: Rubiic generates video using artificial intelligence
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://rubiic.com
  train_ai:
    stance: prohibited
    text: We do not use your content to train models, and we do not publish it.
  train_genai:
    stance: prohibited
    text: We do not use your content to train models, and we do not publish it.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: rubiic-com
provenance_date: '2026-11-10'
provider_name: rubiic-com
provider_slug: rubiic-com
slug: rubiic-com-ai-preferences
source_date: '2026-11-10'
source_filename: rubiic-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rubiic.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: rubiic-com\naid: rubiic-com\nurl: https://rubiic.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train models, and we do not publish it.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your content to train models, and we do not publish it.\nai_use:\n  stance: allowed\n  text: Rubiic generates video using artificial intelligence\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://rubiic.com\n"
source_yaml_url: https://artifacts.apis.io/rubiic-com/ai-preferences/rubiic-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from rubiic-com's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Creative
- Video Generation
- Graphics
- Automation
- MCP
---
