---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawler, scraper, interface, scripts, or other automated means to collect information or otherwise interact with the Services;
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
    content_signals: true
    llms_txt_url: https://www.stellarmls.com/llms.txt
    x-probed: https://www.stellarmls.com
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
name: Stellar MLS
provenance_date: '2026-11-10'
provider_name: Stellar MLS
provider_slug: stellar-mls
slug: stellar-mls-ai-preferences
source_date: '2026-11-10'
source_filename: stellar-mls-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.stellarmls.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Stellar MLS\naid: stellar-mls\nurl: https://www.stellarmls.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, crawler, scraper, interface, scripts, or other automated means to collect information\n    or otherwise interact with the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.stellarmls.com/llms.txt\n  x-probed: https://www.stellarmls.com\n"
source_yaml_url: https://artifacts.apis.io/stellar-mls/ai-preferences/stellar-mls-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Stellar MLS's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Real Estate
- MLS
- RESO
- IDX
---
