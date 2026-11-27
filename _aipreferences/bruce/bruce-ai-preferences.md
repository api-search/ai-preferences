---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scraping, harvesting, or automated collection of data
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: 'OpenAI: AI inference for profile generation and matching (API data auto-deleted within 30 days)'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bruce.bot/llms.txt
    x-probed: https://bruce.bot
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
name: Bruce
provenance_date: '2026-11-09'
provider_name: Bruce
provider_slug: bruce
slug: bruce-ai-preferences
source_date: '2026-11-09'
source_filename: bruce-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bruce.bot/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bruce\naid: bruce\nurl: https://bruce.bot/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: 'OpenAI: AI inference for profile generation and matching (API data auto-deleted within 30 days)'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scraping, harvesting, or automated collection of data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bruce.bot/llms.txt\n\
  \  x-probed: https://bruce.bot\n"
source_yaml_url: https://artifacts.apis.io/bruce/ai-preferences/bruce-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Bruce's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Real Estate
- Mortgage
- Insurance
- Title and Escrow
- Reputation
- Professional Network
- Artificial Intelligence
---
