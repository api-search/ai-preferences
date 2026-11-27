---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search and/or retrieval application, or other device to crawl, scrape, database scrape, screen scrape, harvest, gather, extract, retrieve or index any portion of the Services
  agent_onboarding:
    stance: prohibited
    text: under automated means or under false or fraudulent pretenses constitutes unauthorized use of the Services, and such accounts will be deleted by Ziff Davis.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: in connection with the development or operation of any software program, including but not limited to any artificial intelligence or machine learning model, software, or process (such as training, fine-tuning, embedding, and the like)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.ziffdavis.com
  train_ai:
    stance: prohibited
    text: in connection with the development or operation of any software program, including but not limited to any artificial intelligence or machine learning model, software, or process (such as training, fine-tuning, embedding, and the like)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ziff Davis Enterprise
provenance_date: '2026-11-10'
provider_name: Ziff Davis Enterprise
provider_slug: ziff-davis-enterprise
slug: ziff-davis-enterprise-ai-preferences
source_date: '2026-11-10'
source_filename: ziff-davis-enterprise-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ziffdavis.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ziff Davis Enterprise\naid: ziff-davis-enterprise\nurl: https://www.ziffdavis.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: in connection with the development or operation of any software program, including but not limited to any\n    artificial intelligence or machine learning model, software, or process (such as training, fine-tuning, embedding,\n    and the like)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: in connection with the development or operation of any software program, including but not limited\
  \ to any\n    artificial intelligence or machine learning model, software, or process (such as training, fine-tuning, embedding,\n    and the like)\nagent_onboarding:\n  stance: prohibited\n  text: under automated means or under false or fraudulent pretenses constitutes unauthorized use of the Services,\n    and such accounts will be deleted by Ziff Davis.\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search and/or retrieval application, or other device to crawl, scrape, database\n    scrape, screen scrape, harvest, gather, extract, retrieve or index any portion of the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ziffdavis.com\n"
source_yaml_url: https://artifacts.apis.io/ziff-davis-enterprise/ai-preferences/ziff-davis-enterprise-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Ziff Davis Enterprise's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Digital Media
- Internet
- Publishing
- Cybersecurity
- Marketing Technology
- Technology
- Publicly Traded
---
