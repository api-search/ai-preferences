---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: If you configure the Service or Output for agentic or automated use, including automatically executing generated code or allowing Output to trigger actions without human review, you assume all risks associated with such use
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
    x-probed: https://arena.ai
  train_ai:
    stance: conditional
    text: certain Model Providers may use your Input for purposes including model training.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Arena Intelligence
provenance_date: '2026-11-09'
provider_name: Arena Intelligence
provider_slug: arena-intelligence
slug: arena-intelligence-ai-preferences
source_date: '2026-11-09'
source_filename: arena-intelligence-ai-preferences.yml
source_heading: AI Preferences
source_page: https://platform.arena.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arena Intelligence\naid: arena-intelligence\nurl: https://platform.arena.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: certain Model Providers may use your Input for purposes including model training.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: If you configure the Service or Output for agentic or automated use, including automatically executing generated\n    code or allowing Output to trigger actions without human review, you\
  \ assume all risks associated with such use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://arena.ai\n"
source_yaml_url: https://artifacts.apis.io/arena-intelligence/ai-preferences/arena-intelligence-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Arena Intelligence's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Policy
- Advocacy
- Campaign
- Government
---
