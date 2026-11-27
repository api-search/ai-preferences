---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: attempt to access or search the Services or Content or download Content from the Services through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, data mining tools, or the like) other than the software and/or search agents provided by Own Up
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our website utilizes an AI (Artificial Intelligence) chatbot ("Katina"), which is programmed to provide helpful information and assistance based on available data and predefined algorithms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://ownup.com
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
name: Own Up
provenance_date: '2026-11-10'
provider_name: Own Up
provider_slug: own-up
slug: own-up-ai-preferences
source_date: '2026-11-10'
source_filename: own-up-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ownup.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Own Up\naid: own-up\nurl: https://www.ownup.com/terms-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our website utilizes an AI (Artificial Intelligence) chatbot (\"Katina\"), which is programmed to provide\n    helpful information and assistance based on available data and predefined algorithms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: attempt to access or search the Services or Content or download Content from\
  \ the Services through the use\n    of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, data mining\n    tools, or the like) other than the software and/or search agents provided by Own Up\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ownup.com\n"
source_yaml_url: https://artifacts.apis.io/own-up/ai-preferences/own-up-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Own Up's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Mortgage
- Lending
- Fintech
- Home Loans
- Real Estate
- Marketplace
- Consumer Finance
---
