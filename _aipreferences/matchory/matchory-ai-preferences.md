---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: circumventing, bypassing or disabling usage restrictions or access controls;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customers can query their supplier base and the global Matchory index in natural language via an AI assistant.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://matchory.com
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
name: Matchory
provenance_date: '2026-11-10'
provider_name: Matchory
provider_slug: matchory
slug: matchory-ai-preferences
source_date: '2026-11-10'
source_filename: matchory-ai-preferences.yml
source_heading: AI Preferences
source_page: https://matchory.com/en/gtc
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Matchory\naid: matchory\nurl: https://matchory.com/en/gtc\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customers can query their supplier base and the global Matchory index in natural language via an AI assistant.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: circumventing, bypassing or disabling usage restrictions or access controls;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://matchory.com\n"
source_yaml_url: https://artifacts.apis.io/matchory/ai-preferences/matchory-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Matchory's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Procurement
- Supplier Discovery
- Sourcing
- Supply Chain
- Data Enrichment
- Entity Resolution
- Market Intelligence
- Risk Management
- MCP
---
