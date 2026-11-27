---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, deep link or other similar automated data gathering or extraction tools, program, algorithm or methodology to access, acquire, copy or monitor Kixie.com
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
    llms_txt_url: https://www.kixie.com/llms.txt
    x-probed: https://www.kixie.com
  train_ai:
    stance: allowed
    text: training our machine learning models and artificial intelligence algorithms (“Models”)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kixie
provenance_date: '2026-11-09'
provider_name: Kixie
provider_slug: kixie
slug: kixie-ai-preferences
source_date: '2026-11-09'
source_filename: kixie-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kixie.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kixie\naid: kixie\nurl: https://www.kixie.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: training our machine learning models and artificial intelligence algorithms (“Models”)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, deep link or other similar automated data gathering or extraction tools,\n    program, algorithm or methodology to access, acquire, copy or monitor Kixie.com\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.kixie.com/llms.txt\n  x-probed: https://www.kixie.com\n"
source_yaml_url: https://artifacts.apis.io/kixie/ai-preferences/kixie-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Kixie's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Sales Engagement
- Voice
- Telephony
- SMS
- Messaging
- Contact Center
- Power Dialer
- CRM
- Webhook
- Communications
- Revenue Operations
---
