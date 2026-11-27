---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, crawler, data mining tools, data gathering or extraction tools, artificial intelligence or machine learning systems (including large language models), or other automated means to access, index, collect, harvest, or extract data or content from our Services;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Use any automated means, software, or service, including purchasing agents, automated bidding or buying tools, AI-powered assistants, or any system that submits offers, makes purchases, or completes checkout without direct human initiation and review of each transaction
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.grailed.com/llms.txt
    x-probed: https://www.grailed.com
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
name: Grailed
provenance_date: '2026-11-09'
provider_name: Grailed
provider_slug: grailed
slug: grailed-ai-preferences
source_date: '2026-11-09'
source_filename: grailed-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.grailed.com/about/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Grailed\naid: grailed\nurl: https://www.grailed.com/about/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, crawler, data mining tools, data gathering or extraction tools, artificial\n    intelligence or machine learning systems (including large language models), or other automated means to access,\n    index, collect, harvest, or extract data\
  \ or content from our Services;\nagent_purchases:\n  stance: prohibited\n  text: Use any automated means, software, or service, including purchasing agents, automated bidding or buying\n    tools, AI-powered assistants, or any system that submits offers, makes purchases, or completes checkout without\n    direct human initiation and review of each transaction\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.grailed.com/llms.txt\n  x-probed: https://www.grailed.com\n"
source_yaml_url: https://artifacts.apis.io/grailed/ai-preferences/grailed-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Grailed's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Retail
- Fashion
- Marketplace
- E-Commerce
- Resale
- Streetwear
- Luxury
---
