---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: we may monitor purchases or interactions by AI Agents, restrict AI Agent orders or activity for any reason
  agent_onboarding:
    stance: conditional
    text: If you use AI Agents to use or interact with our Services, including to place orders, you expressly authorize such AI Agents to act as your electronic agent
  agent_purchases:
    stance: conditional
    text: By placing, or authorizing the placing on your behalf, an order for Product(s) or using our Services (in each case, including, but not limited to, through artificial intelligence agents, automated shopping tools, or other electronic agents
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.modaoperandi.com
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
name: Moda Operandi
provenance_date: '2026-11-10'
provider_name: Moda Operandi
provider_slug: moda-operandi
slug: moda-operandi-ai-preferences
source_date: '2026-11-10'
source_filename: moda-operandi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.modaoperandi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Moda Operandi\naid: moda-operandi\nurl: https://www.modaoperandi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: If you use AI Agents to use or interact with our Services, including to place orders, you expressly authorize\n    such AI Agents to act as your electronic agent\nagent_actions:\n  stance: conditional\n  text: we may monitor purchases or interactions by AI Agents, restrict AI Agent orders or activity for\
  \ any reason\nagent_purchases:\n  stance: conditional\n  text: By placing, or authorizing the placing on your behalf, an order for Product(s) or using our Services (in\n    each case, including, but not limited to, through artificial intelligence agents, automated shopping tools,\n    or other electronic agents\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.modaoperandi.com\n"
source_yaml_url: https://artifacts.apis.io/moda-operandi/ai-preferences/moda-operandi-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Moda Operandi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Retail
- E-Commerce
- Fashion
- Luxury
- Marketplace
- Apparel
- Search
- GraphQL
- Product Catalog
---
