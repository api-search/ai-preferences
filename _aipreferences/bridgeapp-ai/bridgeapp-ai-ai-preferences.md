---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by bots or any other automated methods are not permitted.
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
    x-probed: https://bridgeapp.ai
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
name: BridgeApp
provenance_date: '2026-11-09'
provider_name: BridgeApp
provider_slug: bridgeapp-ai
slug: bridgeapp-ai-ai-preferences
source_date: '2026-11-09'
source_filename: bridgeapp-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bridgeapp.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BridgeApp\naid: bridgeapp-ai\nurl: https://bridgeapp.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by bots or any other automated methods are not permitted.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bridgeapp.ai\n"
source_yaml_url: https://artifacts.apis.io/bridgeapp-ai/ai-preferences/bridgeapp-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from BridgeApp's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Workspace
- Team
- Collaboration
- Knowledge Base
---
