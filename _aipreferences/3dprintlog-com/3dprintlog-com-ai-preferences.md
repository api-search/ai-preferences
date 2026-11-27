---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: These tools act on your behalf , with your account's access.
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
    llms_txt_url: https://www.3dprintlog.com/llms.txt
    x-probed: https://3dprintlog.com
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
name: 3D Print Log
provenance_date: '2026-11-09'
provider_name: 3D Print Log
provider_slug: 3dprintlog-com
slug: 3dprintlog-com-ai-preferences
source_date: '2026-11-09'
source_filename: 3dprintlog-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.3dprintlog.com/docs/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 3D Print Log\naid: 3dprintlog-com\nurl: https://www.3dprintlog.com/docs/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: These tools act on your behalf , with your account's access.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.3dprintlog.com/llms.txt\n  x-probed: https://3dprintlog.com\n"
source_yaml_url: https://artifacts.apis.io/3dprintlog-com/ai-preferences/3dprintlog-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from 3D Print Log's own page on 2026-11-09.
synthetic: false
tags:
- 3D Printing
- Software-as-a-Service
- Analytics
- Inventory
- Community
---
