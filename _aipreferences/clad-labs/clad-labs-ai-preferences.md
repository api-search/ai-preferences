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
    stance: allowed
    text: By using them, you instruct us to process relevant Customer Data through our systems and service providers as necessary to provide them.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.useclad.ai/llms.txt
    x-probed: https://cladlabs.ai
  train_ai:
    stance: prohibited
    text: We do not use Customer Data to train our own general-purpose models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Clad Labs
provenance_date: '2026-11-09'
provider_name: Clad Labs
provider_slug: clad-labs
slug: clad-labs-ai-preferences
source_date: '2026-11-09'
source_filename: clad-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.useclad.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clad Labs\naid: clad-labs\nurl: https://www.useclad.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Data to train our own general-purpose models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: By using them, you instruct us to process relevant Customer Data through our systems and service providers\n    as necessary to provide them.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.useclad.ai/llms.txt\n  x-probed: https://cladlabs.ai\n"
source_yaml_url: https://artifacts.apis.io/clad-labs/ai-preferences/clad-labs-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Clad Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Developer Tools
- IDE
- AI Coding Agents
- Code Generation
- Developer Productivity
- Multi-Agent Orchestration
- Y Combinator
---
