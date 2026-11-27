---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use APIs to scrape, mirror, or index the Service in bulk, or to create benchmarking datasets, except as expressly permitted in writing by MemorySync.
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
    llms_txt_url: https://memorysync.io/llms.txt
    x-probed: https://memorysync.io
  train_ai:
    stance: prohibited
    text: MemorySync does not use Customer Data to train foundation models, to advertise to your end users, or for any purpose other than delivering the Service to you.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: memorysync-io
provenance_date: '2026-11-10'
provider_name: memorysync-io
provider_slug: memorysync-io
slug: memorysync-io-ai-preferences
source_date: '2026-11-10'
source_filename: memorysync-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://memorysync.io/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: memorysync-io\naid: memorysync-io\nurl: https://memorysync.io/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: MemorySync does not use Customer Data to train foundation models, to advertise to your end users, or for\n    any purpose other than delivering the Service to you.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use APIs to scrape, mirror, or index the Service in bulk, or to create benchmarking datasets,\n    except\
  \ as expressly permitted in writing by MemorySync.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://memorysync.io/llms.txt\n  x-probed: https://memorysync.io\n"
source_yaml_url: https://artifacts.apis.io/memorysync-io/ai-preferences/memorysync-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from memorysync-io's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Memory
- Infrastructure
- Platform
- Developer Tools
- Company
---
