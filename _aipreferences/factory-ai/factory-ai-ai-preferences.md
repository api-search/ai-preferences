---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Customer acknowledges that all Commands proposed by the Service require explicit Customer approval before execution.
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
    llms_txt_url: https://factory.com/llms.txt
    x-probed: https://factory.ai
  train_ai:
    stance: conditional
    text: freely use, retain and make available Aggregated De-Identified Data for Factory’s business purposes (including without limitation, for purposes of improving, testing, operating, promoting and marketing Factory’s products and services)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Factory
provenance_date: '2026-11-09'
provider_name: Factory
provider_slug: factory-ai
slug: factory-ai-ai-preferences
source_date: '2026-11-09'
source_filename: factory-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://factory.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Factory\naid: factory-ai\nurl: https://factory.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: freely use, retain and make available Aggregated De-Identified Data for Factory’s business purposes (including\n    without limitation, for purposes of improving, testing, operating, promoting and marketing Factory’s products\n    and services)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Customer acknowledges that all Commands proposed\
  \ by the Service require explicit Customer approval before\n    execution.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://factory.com/llms.txt\n  x-probed: https://factory.ai\n"
source_yaml_url: https://artifacts.apis.io/factory-ai/ai-preferences/factory-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Factory's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agents
- Autonomous
- Developer Tools
- Software Engineering
- Code Generation
- DevOps
---
