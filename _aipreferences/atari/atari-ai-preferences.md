---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, iframe, spider, crawler, scraper or other automated means or interface not provided by us to access the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: grounding (including through retrieval-augmented generation (RAG))
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://atari.com/llms.txt
    x-probed: https://atari.com
  train_ai:
    stance: prohibited
    text: You may not use of the Atari web sites or any Atari web sites content — except with prior written consent — in connection with the development, training, fine tuning, grounding (including through retrieval-augmented generation (RAG)), of any large language model
  train_genai:
    stance: prohibited
    text: in connection with the development, training, fine tuning, grounding (including through retrieval-augmented generation (RAG)), of any large language model, foundation model, deep machine learning, generative artificial intelligence model or algorithm
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Atari
provenance_date: '2026-11-09'
provider_name: Atari
provider_slug: atari
slug: atari-ai-preferences
source_date: '2026-11-09'
source_filename: atari-ai-preferences.yml
source_heading: AI Preferences
source_page: https://atari.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atari\naid: atari\nurl: https://atari.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: You may not use of the Atari web sites or any Atari web sites content — except with prior written consent\n    — in connection with the development, training, fine tuning, grounding (including through retrieval-augmented\n    generation (RAG)), of any large language model\ntrain_genai:\n  stance: prohibited\n  text: in connection with the development, training, fine tuning, grounding (including through retrieval-augmented\n    generation (RAG)), of any\
  \ large language model, foundation model, deep machine learning, generative artificial\n    intelligence model or algorithm\nai_use:\n  stance: prohibited\n  text: grounding (including through retrieval-augmented generation (RAG))\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, iframe, spider, crawler, scraper or other automated means or interface not provided by us\n    to access the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://atari.com/llms.txt\n  x-probed: https://atari.com\n"
source_yaml_url: https://artifacts.apis.io/atari/ai-preferences/atari-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Atari's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Video Games
- Gaming
- Consumer Hardware
- Entertainment
- Consoles
- Retro Gaming
- Media
---
