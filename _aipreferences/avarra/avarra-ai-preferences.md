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
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.avarra.ai
  train_ai:
    stance: prohibited
    text: Ramp Systems shall not sell Customer Data or use Customer Data to train or develop any publicly available artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Avarra
provenance_date: '2026-11-09'
provider_name: Avarra
provider_slug: avarra
slug: avarra-ai-preferences
source_date: '2026-11-09'
source_filename: avarra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://avarra.ai/legal/master-service-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Avarra\naid: avarra\nurl: https://avarra.ai/legal/master-service-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Ramp Systems shall not sell Customer Data or use Customer Data to train or develop any publicly available\n    artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://www.avarra.ai\n"
source_yaml_url: https://artifacts.apis.io/avarra/ai-preferences/avarra-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Avarra's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Sales Enablement
- Sales Training
- Artificial Intelligence
- Coaching
- Role-Play Simulation
- Revenue Operations
- Onboarding
- Sales Readiness
- Conversation Intelligence
---
