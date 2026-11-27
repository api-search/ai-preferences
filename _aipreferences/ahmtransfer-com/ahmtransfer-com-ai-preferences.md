---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Do not send automated requests in volumes that disrupt the service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: A request sent from the site, a booking link or an AI assistant is not yet a booking.
  ai_use:
    stance: allowed
    text: the AHM Transfer connector for AI assistants provide information about private airport transfers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ahmtransfer.com/llms.txt
    x-probed: https://ahmtransfer.com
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
name: AHM Transfer
provenance_date: '2026-11-09'
provider_name: AHM Transfer
provider_slug: ahmtransfer-com
slug: ahmtransfer-com-ai-preferences
source_date: '2026-11-09'
source_filename: ahmtransfer-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ahmtransfer.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AHM Transfer\naid: ahmtransfer-com\nurl: https://ahmtransfer.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: the AHM Transfer connector for AI assistants provide information about private airport transfers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Do not send automated requests in volumes that disrupt the service.\nagent_purchases:\n  stance: conditional\n  text: A request sent from the site, a booking link or an AI assistant is not\
  \ yet a booking.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ahmtransfer.com/llms.txt\n  x-probed: https://ahmtransfer.com\n"
source_yaml_url: https://artifacts.apis.io/ahmtransfer-com/ai-preferences/ahmtransfer-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from AHM Transfer's own page on 2026-11-09.
synthetic: false
tags:
- Transportation
- VIP Transfer
- Airport Shuttle
- Turkey
- Travel
---
