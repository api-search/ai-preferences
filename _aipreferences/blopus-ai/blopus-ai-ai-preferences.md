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
    text: Building your own application, agent or product that uses Blopus is exactly what the service is for and is fully permitted.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://blopus.ai
  train_ai:
    stance: conditional
    text: If you republish, store or train on material you find through the service, it is your responsibility to have the rights to do so.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: blopus-ai
provenance_date: '2026-11-09'
provider_name: blopus-ai
provider_slug: blopus-ai
slug: blopus-ai-ai-preferences
source_date: '2026-11-09'
source_filename: blopus-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://blopus.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: blopus-ai\naid: blopus-ai\nurl: https://blopus.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: If you republish, store or train on material you find through the service, it is your responsibility to\n    have the rights to do so.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Building your own application, agent or product that uses Blopus is exactly what the service is for and\n    is fully permitted.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://blopus.ai\n"
source_yaml_url: https://artifacts.apis.io/blopus-ai/ai-preferences/blopus-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from blopus-ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Search
- MCP
---
