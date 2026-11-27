---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reproduce, duplicate, scrape, copy, modify or create derivative works of the Site or the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Ambrook may transmit Customer Content or portions thereof or make certain tools available, such as application programming interfaces (APIs) or Model Context Protocol (MCP) servers, in order to allow Customer to elect to share data to AI Service Providers
  signals:
    ai_txt_url: https://ambrook.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ambrook.com/llms.txt
    x-probed: https://ambrook.com
  train_ai:
    stance: conditional
    text: host, copy, modify, process, disclose, transfer, train on, and otherwise use the Customer Content in an anonymous, de-identified format on a perpetual basis to improve, create, and develop Ambrook's products and services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ambrook
provenance_date: '2026-11-09'
provider_name: Ambrook
provider_slug: ambrook
slug: ambrook-ai-preferences
source_date: '2026-11-09'
source_filename: ambrook-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ambrook.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ambrook\naid: ambrook\nurl: https://ambrook.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: host, copy, modify, process, disclose, transfer, train on, and otherwise use the Customer Content in an\n    anonymous, de-identified format on a perpetual basis to improve, create, and develop Ambrook's products and\n    services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Ambrook may transmit Customer Content or portions thereof or make certain tools available, such as application\n    programming interfaces (APIs) or Model Context Protocol\
  \ (MCP) servers, in order to allow Customer to elect to\n    share data to AI Service Providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Reproduce, duplicate, scrape, copy, modify or create derivative works of the Site or the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://ambrook.com/ai.txt\n  llms_txt_url: https://ambrook.com/llms.txt\n  x-probed: https://ambrook.com\n"
source_yaml_url: https://artifacts.apis.io/ambrook/ai-preferences/ambrook-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Ambrook's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Agriculture
- Accounting
- Bookkeeping
- Payments
- Farm Management
- MCP
---
