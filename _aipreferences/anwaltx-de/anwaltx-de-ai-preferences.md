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
    stance: allowed
    text: Für KI-Antworten übermitteln wir deine Eingaben an KI-Anbieter wie Anthropic, Google und OpenAI.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://anwaltx.de/llms.txt
    x-probed: https://anwaltx.de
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
name: AnwaltX
provenance_date: '2026-11-09'
provider_name: AnwaltX
provider_slug: anwaltx-de
slug: anwaltx-de-ai-preferences
source_date: '2026-11-09'
source_filename: anwaltx-de-ai-preferences.yml
source_heading: AI Preferences
source_page: https://anwaltx.de/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AnwaltX\naid: anwaltx-de\nurl: https://anwaltx.de/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Für KI-Antworten übermitteln wir deine Eingaben an KI-Anbieter wie Anthropic, Google und OpenAI.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://anwaltx.de/llms.txt\n  x-probed: https://anwaltx.de\n"
source_yaml_url: https://artifacts.apis.io/anwaltx-de/ai-preferences/anwaltx-de-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from AnwaltX's own page on 2026-11-09.
synthetic: false
tags:
- Legal Tech
- Artificial Intelligence
- E-Commerce
- Compliance
- Germany
---
