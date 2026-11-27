---
claim_count: 4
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
    stance: prohibited
    text: in connection with the development or operation of any software program
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.babycenter.com
  train_ai:
    stance: prohibited
    text: Use any text, code, image, audio, or other content from any portion of the Services (a) for data set creation, analysis, or manipulation (including activities sometimes called “data mining,” “text and data mining,” or “TDM”) and/or (b) in connection with the development or operation of any software program, including but not limited to any artificial intelligence or machine learning model
  train_genai:
    stance: prohibited
    text: in connection with the development or operation of any software program, including but not limited to any artificial intelligence or machine learning model, software, or process (such as training, fine-tuning, embedding, and the like)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BabyCenter
provenance_date: '2026-11-09'
provider_name: BabyCenter
provider_slug: babycenter
slug: babycenter-ai-preferences
source_date: '2026-11-09'
source_filename: babycenter-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.babycenter.com/help-aboutus-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BabyCenter\naid: babycenter\nurl: https://www.babycenter.com/help-aboutus-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Use any text, code, image, audio, or other content from any portion of the Services (a) for data set creation,\n    analysis, or manipulation (including activities sometimes called “data mining,” “text and data mining,” or “TDM”)\n    and/or (b) in connection with the development or operation of any software program, including but not limited\n    to any artificial intelligence or machine learning model\ntrain_genai:\n  stance: prohibited\n\
  \  text: in connection with the development or operation of any software program, including but not limited to any\n    artificial intelligence or machine learning model, software, or process (such as training, fine-tuning, embedding,\n    and the like)\nai_use:\n  stance: prohibited\n  text: in connection with the development or operation of any software program\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, site search and/or retrieval application, or other devices to crawl, scrape, database\n    scrape, screen scrape, harvest, gather, extract, retrieve or index any portion of the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.babycenter.com\n"
source_yaml_url: https://artifacts.apis.io/babycenter/ai-preferences/babycenter-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from BabyCenter's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Pregnancy
- Parenting
- Health
- Media
- Content
- Mobile App
---
