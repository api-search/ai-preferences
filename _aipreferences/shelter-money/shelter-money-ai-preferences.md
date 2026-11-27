---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or systematically extract data from the Service without our written permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Shelter uses artificial intelligence (AI) powered by multiple providers to generate financial insights, cash flow predictions, and conversational guidance
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://shelter.money/llms.txt
    x-probed: https://shelter.money
  train_ai:
    stance: prohibited
    text: We do not sell your data or use it to train AI models for third parties.
  train_genai:
    stance: prohibited
    text: All providers are contractually prohibited from using API data to train their models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Shelter
provenance_date: '2026-11-10'
provider_name: Shelter
provider_slug: shelter-money
slug: shelter-money-ai-preferences
source_date: '2026-11-10'
source_filename: shelter-money-ai-preferences.yml
source_heading: AI Preferences
source_page: https://shelter.money/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Shelter\naid: shelter-money\nurl: https://shelter.money/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not sell your data or use it to train AI models for third parties.\ntrain_genai:\n  stance: prohibited\n  text: All providers are contractually prohibited from using API data to train their models.\nai_use:\n  stance: allowed\n  text: Shelter uses artificial intelligence (AI) powered by multiple providers to generate financial insights,\n    cash flow predictions, and conversational guidance\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: Scrape, crawl, or systematically extract data from the Service without our written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://shelter.money/llms.txt\n  x-probed: https://shelter.money\n"
source_yaml_url: https://artifacts.apis.io/shelter-money/ai-preferences/shelter-money-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Shelter's own page on 2026-11-10.
synthetic: false
tags:
- Personal Finance
- Budgeting
- Fintech
- MCP
- AI Agents
- Cash Flow Forecasting
---
