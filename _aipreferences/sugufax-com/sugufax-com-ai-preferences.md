---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: 本サービスは、ChatGPT、Claude、Gemini、Grokなどの対話型AIサービス（以下「AIサービス」といいます）との接続機能（以下「AIコネクタ」といいます）を提供します。
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://sugufax.com/llms.txt
    x-probed: https://sugufax.com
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
name: SuguFAX
provenance_date: '2026-11-10'
provider_name: SuguFAX
provider_slug: sugufax-com
slug: sugufax-com-ai-preferences
source_date: '2026-11-10'
source_filename: sugufax-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sugufax.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SuguFAX\naid: sugufax-com\nurl: https://sugufax.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: 本サービスは、ChatGPT、Claude、Gemini、Grokなどの対話型AIサービス（以下「AIサービス」といいます）との接続機能（以下「AIコネクタ」といいます）を提供します。\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://sugufax.com/llms.txt\n  x-probed: https://sugufax.com\n"
source_yaml_url: https://artifacts.apis.io/sugufax-com/ai-preferences/sugufax-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from SuguFAX's own page on 2026-11-10.
synthetic: false
tags:
- Fax
- Mobile
- Artificial Intelligence
- Japan
- Software-as-a-Service
---
