---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You can't attempt to create accounts or access or collect information in unauthorized ways.
  agent_onboarding:
    stance: conditional
    text: This includes creating accounts or collecting information in an automated way without our express permission.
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
    llms_txt_url: https://cooklist.com/llms.txt
    x-probed: https://cooklist.com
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
name: Cooklist
provenance_date: '2026-11-09'
provider_name: Cooklist
provider_slug: cooklist
slug: cooklist-ai-preferences
source_date: '2026-11-09'
source_filename: cooklist-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cooklist.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cooklist\naid: cooklist\nurl: https://cooklist.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: This includes creating accounts or collecting information in an automated way without our express permission.\nagent_actions:\n  stance: conditional\n  text: You can't attempt to create accounts or access or collect information in unauthorized ways.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n\
  \  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://cooklist.com/llms.txt\n  x-probed: https://cooklist.com\n"
source_yaml_url: https://artifacts.apis.io/cooklist/ai-preferences/cooklist-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Cooklist's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Agentic Commerce
- Grocery
- Retail
- AI Assistant
- MCP
- Recipes
- Meal Planning
- E-Commerce
- Personalization
---
