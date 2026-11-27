---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You are expressly prohibited from using any “bot,” spider, scraper, or other means, automated or otherwise, to access, monitor, reproduce or otherwise copy the website’s content for any purpose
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
    x-probed: https://www.embroker.com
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
name: Embroker
provenance_date: '2026-11-09'
provider_name: Embroker
provider_slug: embroker
slug: embroker-ai-preferences
source_date: '2026-11-09'
source_filename: embroker-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.embroker.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Embroker\naid: embroker\nurl: https://www.embroker.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You are expressly prohibited from using any “bot,” spider, scraper, or other means, automated or otherwise,\n    to access, monitor, reproduce or otherwise copy the website’s content for any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.embroker.com\n"
source_yaml_url: https://artifacts.apis.io/embroker/ai-preferences/embroker-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Embroker's own page on 2026-11-09.
synthetic: false
tags:
- Insurance
- Business Insurance
- Commercial Insurance
- Insurtech
- Digital Insurance
- Brokerage
- Managing General Agent
- Cyber Insurance
- Professional Liability
- Directors and Officers
- Startups
- Law Firms
- Risk Management
---
