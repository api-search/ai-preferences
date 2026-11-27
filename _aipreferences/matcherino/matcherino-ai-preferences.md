---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated software or computer system to search for, reserve, buy or otherwise obtain tickets, discount codes, promotional codes, vouchers, gift cards or any other items available on the Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: use any automated software or computer system to search for, reserve, buy or otherwise obtain tickets, discount codes, promotional codes, vouchers, gift cards or any other items available on the Site
  ai_use:
    stance: allowed
    text: Third Party Services include providers of artificial intelligence technology, including large language models, used to operate features of the Services such as the Chat Assistant described in Section 5.12.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://matcherino.com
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
name: Matcherino
provenance_date: '2026-11-10'
provider_name: Matcherino
provider_slug: matcherino
slug: matcherino-ai-preferences
source_date: '2026-11-10'
source_filename: matcherino-ai-preferences.yml
source_heading: AI Preferences
source_page: https://matcherino.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Matcherino\naid: matcherino\nurl: https://matcherino.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Third Party Services include providers of artificial intelligence technology, including large language models,\n    used to operate features of the Services such as the Chat Assistant described in Section 5.12.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated software or computer system to search for, reserve,\
  \ buy or otherwise obtain tickets, discount\n    codes, promotional codes, vouchers, gift cards or any other items available on the Site\nagent_purchases:\n  stance: prohibited\n  text: use any automated software or computer system to search for, reserve, buy or otherwise obtain tickets, discount\n    codes, promotional codes, vouchers, gift cards or any other items available on the Site\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://matcherino.com\n"
source_yaml_url: https://artifacts.apis.io/matcherino/ai-preferences/matcherino-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Matcherino's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Esports
- Gaming
- Tournaments
- Crowdfunding
- Payments
- Payouts
- Sponsorship
---
