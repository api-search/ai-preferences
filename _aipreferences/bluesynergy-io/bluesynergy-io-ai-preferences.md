---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Provider assumes zero liability for probabilistic memory hallucinations or autonomous actions executed by downstream agent tools (e.g., automated code execution in IDEs).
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
    llms_txt_url: null
    x-probed: https://bluesynergy.io
  train_ai:
    stance: prohibited
    text: Utilize Cortex outputs, memory schemas, or living document ontologies to train, benchmark, or construct a competing autonomous cognitive memory service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Blue Synergy
provenance_date: '2026-11-09'
provider_name: Blue Synergy
provider_slug: bluesynergy-io
slug: bluesynergy-io-ai-preferences
source_date: '2026-11-09'
source_filename: bluesynergy-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bluesynergy.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Blue Synergy\naid: bluesynergy-io\nurl: https://bluesynergy.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Utilize Cortex outputs, memory schemas, or living document ontologies to train, benchmark, or construct\n    a competing autonomous cognitive memory service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Provider assumes zero liability for probabilistic memory hallucinations or autonomous actions executed by\n    downstream agent\
  \ tools (e.g., automated code execution in IDEs).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bluesynergy.io\n"
source_yaml_url: https://artifacts.apis.io/bluesynergy-io/ai-preferences/bluesynergy-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Blue Synergy's own page on 2026-11-09.
synthetic: false
tags:
- Enterprise AI
- AI Integration
- Workflow Orchestration
- Private RAG
- MedTech AI
- SaaS Platform
---
