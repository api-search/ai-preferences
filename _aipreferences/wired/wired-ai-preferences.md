---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any bots, cheats, macros, scripts, or run Maillist, Listserv or any form of autoresponder, or use any other automated process
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: grounding (including through RAG) or operation of any software or service
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.wired.com
  train_ai:
    stance: prohibited
    text: including but not limited to any purpose related to data mining and/or the training, development, testing, fine-tuning, improvement, grounding (including through RAG) or operation of any software or service
  train_genai:
    stance: conditional
    text: in connection with the development, training, fine tuning, grounding (including through retrieval-augmented generation (RAG)), of any large language model, foundation model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Wired
provenance_date: '2026-11-10'
provider_name: Wired
provider_slug: wired
slug: wired-ai-preferences
source_date: '2026-11-10'
source_filename: wired-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.condenast.com/user-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wired\naid: wired\nurl: https://www.condenast.com/user-agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: including but not limited to any purpose related to data mining and/or the training, development, testing,\n    fine-tuning, improvement, grounding (including through RAG) or operation of any software or service\ntrain_genai:\n  stance: conditional\n  text: in connection with the development, training, fine tuning, grounding (including through retrieval-augmented\n    generation (RAG)), of any large language model, foundation model\nai_use:\n  stance: prohibited\n\
  \  text: grounding (including through RAG) or operation of any software or service\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any bots, cheats, macros, scripts, or run Maillist, Listserv or any form of autoresponder, or use any\n    other automated process\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.wired.com\n"
source_yaml_url: https://artifacts.apis.io/wired/ai-preferences/wired-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Wired's own page on 2026-11-10.
synthetic: false
tags:
- Content
- Innovation
- Media
- News
- RSS
- Science
- Technology News
---
