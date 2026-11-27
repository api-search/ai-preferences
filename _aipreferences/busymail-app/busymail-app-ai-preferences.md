---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'Grant that client the access you choose for the token: reading your mail through Busymail, including your feed, the full content of conversations, your search results, mail you have sent, and the contents of any file attached to your mail'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: extracts structured signals from your messages using large language models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://busymail.app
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
name: Busymail
provenance_date: '2026-11-09'
provider_name: Busymail
provider_slug: busymail-app
slug: busymail-app-ai-preferences
source_date: '2026-11-09'
source_filename: busymail-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://busymail.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Busymail\naid: busymail-app\nurl: https://busymail.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: extracts structured signals from your messages using large language models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'Grant that client the access you choose for the token: reading your mail through Busymail, including your\n    feed, the full content of conversations, your search results, mail you have sent, and the contents of any file\n\
  \    attached to your mail'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://busymail.app\n"
source_yaml_url: https://artifacts.apis.io/busymail-app/ai-preferences/busymail-app-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Busymail's own page on 2026-11-09.
synthetic: false
tags:
- Email
- Artificial Intelligence
- Productivity
- Software-as-a-Service
- IMAP
- Company
---
