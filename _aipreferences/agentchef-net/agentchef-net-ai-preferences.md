---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'Anything that agent does is done on your behalf and at your direction: writing recipes, sending messages to your household, and, if you allow it, filling an online grocery cart.'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Purchases are made by you or your agent with the retailer of your choice, under that retailer's terms.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentchef.net/llms.txt
    x-probed: https://agentchef.net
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
name: Agent Chef
provenance_date: '2026-11-09'
provider_name: Agent Chef
provider_slug: agentchef-net
slug: agentchef-net-ai-preferences
source_date: '2026-11-09'
source_filename: agentchef-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentchef.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Chef\naid: agentchef-net\nurl: https://agentchef.net/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'Anything that agent does is done on your behalf and at your direction: writing recipes, sending messages\n    to your household, and, if you allow it, filling an online grocery cart.'\nagent_purchases:\n  stance: conditional\n  text: Purchases are made by you or your agent with the\
  \ retailer of your choice, under that retailer's terms.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentchef.net/llms.txt\n  x-probed: https://agentchef.net\n"
source_yaml_url: https://artifacts.apis.io/agentchef-net/ai-preferences/agentchef-net-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Agent Chef's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Dinner Planning
- Family
- Meal Service
---
