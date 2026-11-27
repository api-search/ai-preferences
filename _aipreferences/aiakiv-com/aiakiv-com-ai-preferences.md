---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for how you, your teammates and the AI agents you connect use the Service.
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
    llms_txt_url: https://www.aiakiv.com/llms.txt
    x-probed: https://www.aiakiv.com
  train_ai:
    stance: prohibited
    text: We do not use Your Content to train third-party foundation models.
  train_genai:
    stance: prohibited
    text: We do not use Your Content to train third-party foundation models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AiAkiv
provenance_date: '2026-11-09'
provider_name: AiAkiv
provider_slug: aiakiv-com
slug: aiakiv-com-ai-preferences
source_date: '2026-11-09'
source_filename: aiakiv-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aiakiv.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AiAkiv\naid: aiakiv-com\nurl: https://www.aiakiv.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Your Content to train third-party foundation models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use Your Content to train third-party foundation models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for how you, your teammates and the AI agents you connect use the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.aiakiv.com/llms.txt\n  x-probed: https://www.aiakiv.com\n"
source_yaml_url: https://artifacts.apis.io/aiakiv-com/ai-preferences/aiakiv-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from AiAkiv's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Knowledge Management
- Team Collaboration
- Memory
- RAG
---
