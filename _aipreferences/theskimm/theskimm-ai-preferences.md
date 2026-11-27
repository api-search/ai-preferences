---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, site search and/or retrieval application, or other devices to crawl, scrape, database scrape, screen scrape, harvest, gather, extract, retrieve or index any portion of the Services;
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
    x-probed: https://www.theskimm.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: in connection with the development or operation of any software program, including but not limited to any artificial intelligence or machine learning model, software, or process (such as training, fine-tuning, embedding, and the like)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TheSkimm
provenance_date: '2026-11-10'
provider_name: TheSkimm
provider_slug: theskimm
slug: theskimm-ai-preferences
source_date: '2026-11-10'
source_filename: theskimm-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.theskimm.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TheSkimm\naid: theskimm\nurl: https://www.theskimm.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: in connection with the development or operation of any software program, including but not limited to any\n    artificial intelligence or machine learning model, software, or process (such as training, fine-tuning, embedding,\n    and the like)\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider,\
  \ site search and/or retrieval application, or other devices to crawl, scrape, database\n    scrape, screen scrape, harvest, gather, extract, retrieve or index any portion of the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.theskimm.com\n"
source_yaml_url: https://artifacts.apis.io/theskimm/ai-preferences/theskimm-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from TheSkimm's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Media
- Newsletters
- Email
- Content
- Publishing
- Women
- Wellness
---
