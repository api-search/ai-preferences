---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may choose to connect authorized third-party applications, services, or automated or AI-powered agents to your account, including through protocols that let them access or act on the Evernote Service on your behalf.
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
    llms_txt_url: https://evernote.com/llms.txt
    x-probed: https://evernote.com
  train_ai:
    stance: prohibited
    text: We do not use what you provide to, or receive from, those features to train artificial intelligence models or tools.
  train_genai:
    stance: prohibited
    text: We do not use what you provide to, or receive from, those features to train artificial intelligence models or tools.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: evernote
provenance_date: '2026-11-09'
provider_name: evernote
provider_slug: evernote
slug: evernote-ai-preferences
source_date: '2026-11-09'
source_filename: evernote-ai-preferences.yml
source_heading: AI Preferences
source_page: https://evernote.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: evernote\naid: evernote\nurl: https://evernote.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: We do not use what you provide to, or receive from, those features to train artificial intelligence models\n    or tools.\ntrain_genai:\n  stance: prohibited\n  text: We do not use what you provide to, or receive from, those features to train artificial intelligence models\n    or tools.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may choose to\
  \ connect authorized third-party applications, services, or automated or AI-powered agents\n    to your account, including through protocols that let them access or act on the Evernote Service on your behalf.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://evernote.com/llms.txt\n  x-probed: https://evernote.com\n"
source_yaml_url: https://artifacts.apis.io/evernote/ai-preferences/evernote-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from evernote's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Note Taking
- Productivity
- Knowledge Management
- Notes
- Content
- Software-as-a-Service
- Sync
---
