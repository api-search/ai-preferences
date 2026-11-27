---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawler, scraper or other automated means or interface not provided by us to access the Platform and the Site or to extract data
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
    llms_txt_url: https://www.siena.cx/llms.txt
    x-probed: https://siena.cx
  train_ai:
    stance: prohibited
    text: or (ii) train any such model on User Content.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Siena
provenance_date: '2026-11-10'
provider_name: Siena
provider_slug: siena
slug: siena-ai-preferences
source_date: '2026-11-10'
source_filename: siena-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.siena.cx/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Siena\naid: siena\nurl: https://www.siena.cx/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: or (ii) train any such model on User Content.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, crawler, scraper or other automated means or interface not provided by us to access\n    the Platform and the Site or to extract data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.siena.cx/llms.txt\n  x-probed: https://siena.cx\n"
source_yaml_url: https://artifacts.apis.io/siena/ai-preferences/siena-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Siena's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Customer Service
- Customer Experience
- Conversational AI
- E-Commerce
- Support Automation
---
