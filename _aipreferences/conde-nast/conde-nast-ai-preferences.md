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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.condenast.com
  train_ai:
    stance: prohibited
    text: including but not limited to any purpose related to data mining and/or the training, development, testing, fine-tuning, improvement, grounding (including through RAG) or operation of any software or service
  train_genai:
    stance: conditional
    text: Non-commercial use does not include use of the Service
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Condé Nast
provenance_date: '2026-11-09'
provider_name: Condé Nast
provider_slug: conde-nast
slug: conde-nast-ai-preferences
source_date: '2026-11-09'
source_filename: conde-nast-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.condenast.com/user-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Condé Nast\naid: conde-nast\nurl: https://www.condenast.com/user-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: including but not limited to any purpose related to data mining and/or the training, development, testing,\n    fine-tuning, improvement, grounding (including through RAG) or operation of any software or service\ntrain_genai:\n  stance: conditional\n  text: Non-commercial use does not include use of the Service\nai_use:\n  stance: prohibited\n  text: grounding (including through RAG) or operation of any software or service\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any bots, cheats, macros, scripts, or run Maillist, Listserv or any form of autoresponder, or use any\n    other automated process\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.condenast.com\n"
source_yaml_url: https://artifacts.apis.io/conde-nast/ai-preferences/conde-nast-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Condé Nast's own page on 2026-11-09.
synthetic: false
tags:
- Media
- Publishing
- Magazines
- News
- Journalism
- RSS
- Video
- JSON-LD
- Schema.org
---
