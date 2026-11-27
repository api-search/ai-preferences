---
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.moia.io
  train_ai:
    stance: prohibited
    text: You also acknowledge and agree that you may not use the Site or materials provided through the Site to create, train, or improve an AI Tool (as defined below).
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MOIA
provenance_date: '2026-11-10'
provider_name: MOIA
provider_slug: moia
slug: moia-ai-preferences
source_date: '2026-11-10'
source_filename: moia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.moia.io/en-US/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MOIA\naid: moia\nurl: https://www.moia.io/en-US/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You also acknowledge and agree that you may not use the Site or materials provided through the Site to create,\n    train, or improve an AI Tool (as defined below).\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://www.moia.io\n"
source_yaml_url: https://artifacts.apis.io/moia/ai-preferences/moia-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from MOIA's own page on 2026-11-10.
synthetic: false
tags:
- Autonomous Mobility
- Ridepooling
- Transportation
- Cities
- Software
---
