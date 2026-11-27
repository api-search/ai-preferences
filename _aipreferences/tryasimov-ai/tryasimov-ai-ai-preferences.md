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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://tryasimov.ai
  train_ai:
    stance: allowed
    text: Asimov may use accepted data for robotics and AI dataset operations, including sale, licensing, sublicensing, customer sharing, annotation, evaluation, and model-development uses, as permitted by your consent and applicable agreements.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Asimov
provenance_date: '2026-11-10'
provider_name: Asimov
provider_slug: tryasimov-ai
slug: tryasimov-ai-ai-preferences
source_date: '2026-11-10'
source_filename: tryasimov-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tryasimov.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Asimov\naid: tryasimov-ai\nurl: https://tryasimov.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Asimov may use accepted data for robotics and AI dataset operations, including sale, licensing, sublicensing,\n    customer sharing, annotation, evaluation, and model-development uses, as permitted by your consent and applicable\n    agreements.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://tryasimov.ai\n"
source_yaml_url: https://artifacts.apis.io/tryasimov-ai/ai-preferences/tryasimov-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Asimov's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Robotics
- Data
- Artificial Intelligence
- Human Intelligence
---
