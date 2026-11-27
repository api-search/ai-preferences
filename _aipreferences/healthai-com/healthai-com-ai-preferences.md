---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Manipulating votes (multiple accounts, bots, incentivized voting without disclosure) is grounds for termination and forfeiture of pending payouts.
  agent_onboarding:
    stance: prohibited
    text: no scraping or automated account creation
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Clarity's answers are generated from community report data and a citation-backed evidence engine
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://healthai.com/llms.txt
    x-probed: https://healthai.com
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
name: healthai-com
provenance_date: '2026-11-09'
provider_name: healthai-com
provider_slug: healthai-com
slug: healthai-com-ai-preferences
source_date: '2026-11-09'
source_filename: healthai-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.healthai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: healthai-com\naid: healthai-com\nurl: https://app.healthai.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Clarity's answers are generated from community report data and a citation-backed evidence engine\nagent_onboarding:\n  stance: prohibited\n  text: no scraping or automated account creation\nagent_actions:\n  stance: prohibited\n  text: Manipulating votes (multiple accounts, bots, incentivized voting without disclosure) is grounds for termination\n    and forfeiture of pending payouts.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://healthai.com/llms.txt\n  x-probed: https://healthai.com\n"
source_yaml_url: https://artifacts.apis.io/healthai-com/ai-preferences/healthai-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from healthai-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Artificial Intelligence
- Evidence
- Tools
---
