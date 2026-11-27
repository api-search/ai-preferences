---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scraping or automatically collecting data from the Marketplace through web scraping, bots, crawlers, or any other automated means without explicit written consent from 21st Labs Inc.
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
    llms_txt_url: https://21st.dev/llms.txt
    x-probed: https://21st.dev
  train_ai:
    stance: prohibited
    text: Using any content, code, or data from the Marketplace to train artificial intelligence models, machine learning systems, or similar technologies without explicit written consent from 21st Labs Inc.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 21st
provenance_date: '2026-11-09'
provider_name: 21st
provider_slug: 21st
slug: 21st-ai-preferences
source_date: '2026-11-09'
source_filename: 21st-ai-preferences.yml
source_heading: AI Preferences
source_page: https://21st.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 21st\naid: 21st\nurl: https://21st.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Using any content, code, or data from the Marketplace to train artificial intelligence models, machine learning\n    systems, or similar technologies without explicit written consent from 21st Labs Inc.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scraping or automatically collecting data from the Marketplace through web scraping, bots, crawlers, or\n\
  \    any other automated means without explicit written consent from 21st Labs Inc.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://21st.dev/llms.txt\n  x-probed: https://21st.dev\n"
source_yaml_url: https://artifacts.apis.io/21st/ai-preferences/21st-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from 21st's own page on 2026-11-09.
synthetic: false
tags:
- Company
- UI Components
- React
- MCP
- Developer Tools
- Artificial Intelligence
- Agents
- Design Systems
- Frontend
- Component Registry
---
