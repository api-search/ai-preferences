---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You will not use any robot, spider, other automated device, or software process to monitor, post to, or copy any content from the Service, except through APIs explicitly made available by Files.com.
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
    llms_txt_url: https://www.files.com/llms.txt
    x-probed: https://files.com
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
name: Files.com
provenance_date: '2026-11-09'
provider_name: Files.com
provider_slug: files
slug: files-ai-preferences
source_date: '2026-11-09'
source_filename: files-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.files.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Files.com\naid: files\nurl: https://www.files.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You will not use any robot, spider, other automated device, or software process to monitor, post to, or\n    copy any content from the Service, except through APIs explicitly made available by Files.com.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.files.com/llms.txt\n  x-probed: https://files.com\n"
source_yaml_url: https://artifacts.apis.io/files/ai-preferences/files-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Files.com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- File Transfer
- Cloud Storage
- Automation
- Security
---
