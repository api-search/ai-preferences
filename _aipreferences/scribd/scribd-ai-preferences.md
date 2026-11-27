---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use robots, spiders, scrapers, bots, text or data mining tools, or other automated means to access the Services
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
    llms_txt_url: null
    x-probed: https://www.scribd.com
  train_ai:
    stance: prohibited
    text: Use any content made available through the Services for the purpose of training, fine-tuning, or otherwise developing a large language model or similar artificial intelligence system.
  train_genai:
    stance: prohibited
    text: Use any content made available through the Services for the purpose of training, fine-tuning, or otherwise developing a large language model or similar artificial intelligence system.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Scribd
provenance_date: '2026-11-10'
provider_name: Scribd
provider_slug: scribd
slug: scribd-ai-preferences
source_date: '2026-11-10'
source_filename: scribd-ai-preferences.yml
source_heading: AI Preferences
source_page: https://support.scribd.com/hc/en-us/articles/210129326-Global-Terms-of-Use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scribd\naid: scribd\nurl: https://support.scribd.com/hc/en-us/articles/210129326-Global-Terms-of-Use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any content made available through the Services for the purpose of training, fine-tuning, or otherwise\n    developing a large language model or similar artificial intelligence system.\ntrain_genai:\n  stance: prohibited\n  text: Use any content made available through the Services for the purpose of training, fine-tuning, or otherwise\n    developing a large language model or similar artificial intelligence system.\nai_use:\n  stance:\
  \ unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use robots, spiders, scrapers, bots, text or data mining tools, or other automated means to access the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.scribd.com\n"
source_yaml_url: https://artifacts.apis.io/scribd/ai-preferences/scribd-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Scribd's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Documents
- Ebooks
- Audiobooks
- Publishing
- Content
- Subscription
- Media
- Reading
---
