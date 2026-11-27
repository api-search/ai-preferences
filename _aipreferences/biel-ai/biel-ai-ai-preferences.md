---
claim_count: 2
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
    content_signals: true
    llms_txt_url: https://biel.ai/llms.txt
    x-probed: https://biel.ai
  train_ai:
    stance: prohibited
    text: We do not use indexed content or end-user conversations to train AI models.
  train_genai:
    stance: prohibited
    text: We do not use indexed content or end-user conversations to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: biel-ai
provenance_date: '2026-11-09'
provider_name: biel-ai
provider_slug: biel-ai
slug: biel-ai-ai-preferences
source_date: '2026-11-09'
source_filename: biel-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://biel.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: biel-ai\naid: biel-ai\nurl: https://biel.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use indexed content or end-user conversations to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use indexed content or end-user conversations to train AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://biel.ai/llms.txt\n\
  \  x-probed: https://biel.ai\n"
source_yaml_url: https://artifacts.apis.io/biel-ai/ai-preferences/biel-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from biel-ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Documentation
- Assistant
- RAG
- Integration
---
