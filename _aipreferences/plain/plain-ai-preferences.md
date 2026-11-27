---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://www.plain.com/llms.txt
    x-probed: https://www.plain.com
  train_ai:
    stance: conditional
    text: Except with the prior written consent of Subscriber, Plain shall not, and shall not permit any third party to, use Subscriber Data to create, develop, train, fine-tune or otherwise improve any artificial intelligence models or machine-based systems
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Plain
provenance_date: '2026-11-10'
provider_name: Plain
provider_slug: plain
slug: plain-ai-preferences
source_date: '2026-11-10'
source_filename: plain-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.plain.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Plain\naid: plain\nurl: https://www.plain.com/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Except with the prior written consent of Subscriber, Plain shall not, and shall not permit any third party\n    to, use Subscriber Data to create, develop, train, fine-tune or otherwise improve any artificial intelligence\n    models or machine-based systems\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.plain.com/llms.txt\n  x-probed: https://www.plain.com\n"
source_yaml_url: https://artifacts.apis.io/plain/ai-preferences/plain-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Plain's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Customer Service
- Help Desk
- Support
- Software-as-a-Service
- GraphQL
- Webhook
- MCP
- Developer Tools
---
