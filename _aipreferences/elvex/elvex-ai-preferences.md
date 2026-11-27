---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider or other automatic device, process or means to access the Service for any purpose, including monitoring or copying any of the material on the Service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Company may process Input and Output through our own GenAI Provider for internal purposes.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.elvex.com/llms.txt
    x-probed: https://www.elvex.com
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
name: elvex
provenance_date: '2026-11-09'
provider_name: elvex
provider_slug: elvex
slug: elvex-ai-preferences
source_date: '2026-11-09'
source_filename: elvex-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.elvex.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: elvex\naid: elvex\nurl: https://www.elvex.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Company may process Input and Output through our own GenAI Provider for internal purposes.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider or other automatic device, process or means to access the Service for any purpose,\n    including monitoring or copying any of the material on the Service.\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.elvex.com/llms.txt\n  x-probed: https://www.elvex.com\n"
source_yaml_url: https://artifacts.apis.io/elvex/ai-preferences/elvex-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from elvex's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Enterprise
- Platform
- Automation
- Integration
- Company
---
