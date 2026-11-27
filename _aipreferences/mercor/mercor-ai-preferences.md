---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any robot, spider, scraper, off-line reader, data mining tool, data gathering or extraction tool, or any other automated means to access the Service
  agent_onboarding:
    stance: prohibited
    text: or other automated methods are not permitted.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.mercor.com/llms.txt
    x-probed: https://www.mercor.com
  train_ai:
    stance: prohibited
    text: use any content available on or via the Service (including any caption information, keywords, or other metadata) for any machine learning and/or artificial intelligence training or development purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mercor
provenance_date: '2026-11-10'
provider_name: Mercor
provider_slug: mercor
slug: mercor-ai-preferences
source_date: '2026-11-10'
source_filename: mercor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mercor.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mercor\naid: mercor\nurl: https://www.mercor.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use any content available on or via the Service (including any caption information, keywords, or other metadata)\n    for any machine learning and/or artificial intelligence training or development purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: or other automated methods are not permitted.\nagent_actions:\n  stance: conditional\n  text: use any robot, spider, scraper, off-line\
  \ reader, data mining tool, data gathering or extraction tool, or\n    any other automated means to access the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.mercor.com/llms.txt\n  x-probed: https://www.mercor.com\n"
source_yaml_url: https://artifacts.apis.io/mercor/ai-preferences/mercor-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Mercor's own page on 2026-11-10.
synthetic: false
tags:
- Talent Marketplace
- Human Intelligence
- RLHF
- SFT
- AI Evals
- Data Pipeline
- APEX Benchmarks
---
