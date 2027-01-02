---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'The app cannot order: only you place a paid order, signed in on our order page, with “Order and pay”.'
  agent_onboarding:
    stance: conditional
    text: When you first sign in or connect an app, you accept these terms with the button on that page.
  agent_purchases:
    stance: prohibited
    text: 'The app cannot order: only you place a paid order, signed in on our order page, with “Order and pay”.'
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://agentletterdesk.com/llms.txt
    x-probed: https://agentletterdesk.com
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
name: Agent Letter Desk
provenance_date: '2026-11-09'
provider_name: Agent Letter Desk
provider_slug: agentletterdesk-com
slug: agentletterdesk-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentletterdesk-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentletterdesk.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Letter Desk\naid: agentletterdesk-com\nurl: https://agentletterdesk.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: When you first sign in or connect an app, you accept these terms with the button on that page.\nagent_actions:\n  stance: conditional\n  text: 'The app cannot order: only you place a paid order, signed in on our order page, with “Order and pay”.'\nagent_purchases:\n  stance: prohibited\n  text: 'The app cannot order:\
  \ only you place a paid order, signed in on our order page, with “Order and pay”.'\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://agentletterdesk.com/llms.txt\n  x-probed: https://agentletterdesk.com\n"
source_yaml_url: https://artifacts.apis.io/agentletterdesk-com/ai-preferences/agentletterdesk-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Agent Letter Desk's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Mail
- Certified Mail
- Letter Service
- Automation
- Company
---
