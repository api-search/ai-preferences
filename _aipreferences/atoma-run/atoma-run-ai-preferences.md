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
    stance: conditional
    text: Every run can use the platform's catalogue of agents, learned recipes and trust history. What a run learns can update that catalogue and history for later runs, including runs by other organisations.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://atoma.run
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
name: Atoma
provenance_date: '2026-11-09'
provider_name: Atoma
provider_slug: atoma-run
slug: atoma-run-ai-preferences
source_date: '2026-11-09'
source_filename: atoma-run-ai-preferences.yml
source_heading: AI Preferences
source_page: https://atoma.run/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atoma\naid: atoma-run\nurl: https://atoma.run/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Every run can use the platform's catalogue of agents, learned recipes and trust history. What a run learns\n    can update that catalogue and history for later runs, including runs by other organisations.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://atoma.run\n"
source_yaml_url: https://artifacts.apis.io/atoma-run/ai-preferences/atoma-run-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Atoma's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Workflows
- Coordination
- Platform
---
