---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any other automated access — including scraping, crawling, agents, headless browsers, or bulk retrieval tools operating outside the AI Connectors or API — is prohibited
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The Service may be queried from third-party AI platforms only through the AI Connectors published by RED Atlas
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://atlas.red/llms.txt
    x-probed: https://atlas.red
  train_ai:
    stance: prohibited
    text: You shall not, and shall not permit or enable any third party (including any AI platform, model provider, or data aggregator) to, use the Service or any RED Atlas Data to train, pre-train, fine-tune, calibrate, ground, embed, benchmark, evaluate, or otherwise develop or improve any machine-learning or artificial-intelligence model
  train_genai:
    stance: prohibited
    text: or otherwise develop or improve any machine-learning or artificial-intelligence model, system, or dataset
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RED Atlas Inc
provenance_date: '2026-11-09'
provider_name: RED Atlas Inc
provider_slug: atlas-red
slug: atlas-red-ai-preferences
source_date: '2026-11-09'
source_filename: atlas-red-ai-preferences.yml
source_heading: AI Preferences
source_page: https://atlas.red/en/notices/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RED Atlas Inc\naid: atlas-red\nurl: https://atlas.red/en/notices/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not, and shall not permit or enable any third party (including any AI platform, model provider,\n    or data aggregator) to, use the Service or any RED Atlas Data to train, pre-train, fine-tune, calibrate, ground,\n    embed, benchmark, evaluate, or otherwise develop or improve any machine-learning or artificial-intelligence\n    model\ntrain_genai:\n  stance: prohibited\n  text: or otherwise develop or improve any machine-learning or artificial-intelligence\
  \ model, system, or dataset\nai_use:\n  stance: conditional\n  text: The Service may be queried from third-party AI platforms only through the AI Connectors published by RED\n    Atlas\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Any other automated access — including scraping, crawling, agents, headless browsers, or bulk retrieval\n    tools operating outside the AI Connectors or API — is prohibited\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://atlas.red/llms.txt\n  x-probed: https://atlas.red\n"
source_yaml_url: https://artifacts.apis.io/atlas-red/ai-preferences/atlas-red-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from RED Atlas Inc's own page on 2026-11-09.
synthetic: false
tags:
- Real Estate
- Puerto Rico
- Data Platform
- AI Integration
- Property Records
---
