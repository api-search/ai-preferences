---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: introduce software or automated agents or scripts into the Service so as to produce multiple accounts, generate automated searches, requests or queries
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
    llms_txt_url: https://www.mailchannels.com/llms.txt
    x-probed: https://mailchannels.com
  train_ai:
    stance: allowed
    text: to create algorithms, train machine learning models, and write computer software that help MailChannels spot abusive accounts and Spam
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MailChannels
provenance_date: '2026-11-10'
provider_name: MailChannels
provider_slug: mailchannels
slug: mailchannels-ai-preferences
source_date: '2026-11-10'
source_filename: mailchannels-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mailchannels.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MailChannels\naid: mailchannels\nurl: https://www.mailchannels.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: to create algorithms, train machine learning models, and write computer software that help MailChannels\n    spot abusive accounts and Spam\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: introduce software or automated agents or scripts into the Service so as to produce multiple accounts, generate\n\
  \    automated searches, requests or queries\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.mailchannels.com/llms.txt\n  x-probed: https://mailchannels.com\n"
source_yaml_url: https://artifacts.apis.io/mailchannels/ai-preferences/mailchannels-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from MailChannels's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Email
- SMTP
- Platform
---
