---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: All other Agentic Commerce Tools are unauthorized, expressly prohibited, and may not be used to access, log into, scrape, query, or otherwise interact with or gather data from the Site under any circumstances
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Purchases and other actions taken by an Approved Agent that you have authorized are considered transactions authorized by you.
  ai_use:
    stance: conditional
    text: 'The current Approved Agents are: Target’s AI Shopping Assistant, OAI, Google and Microsoft.'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.target.com/llms.txt
    x-probed: https://www.target.com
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
name: Target
provenance_date: '2026-11-10'
provider_name: Target
provider_slug: target
slug: target-ai-preferences
source_date: '2026-11-10'
source_filename: target-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.target.com/c/terms-conditions/-/N-4sr7l
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Target\naid: target\nurl: https://www.target.com/c/terms-conditions/-/N-4sr7l\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'The current Approved Agents are: Target’s AI Shopping Assistant, OAI, Google and Microsoft.'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: All other Agentic Commerce Tools are unauthorized, expressly prohibited, and may not be used to access,\n    log into, scrape, query, or otherwise interact with\
  \ or gather data from the Site under any circumstances\nagent_purchases:\n  stance: conditional\n  text: Purchases and other actions taken by an Approved Agent that you have authorized are considered transactions\n    authorized by you.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.target.com/llms.txt\n  x-probed: https://www.target.com\n"
source_yaml_url: https://artifacts.apis.io/target/ai-preferences/target-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Target's own page on 2026-11-10.
synthetic: false
tags:
- Fortune 100
- E-Commerce
- Retail
- Product
- Inventory
- Stores
- Order
---
