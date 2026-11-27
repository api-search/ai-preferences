---
api_specs:
- filename: metamask-token-api-openapi.yml
  format: yaml
  label: MetaMask Token API
  slug: metamask-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamask/openapi/metamask-token-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You must ensure that any AI Agent deployed by you is configured to interact with the Offerings in a manner that complies with the Acceptable Use Policy in Section 13.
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
    llms_txt_url: https://metamask.com/llms.txt
    x-probed: https://metamask.io
  train_ai:
    stance: conditional
    text: we may use de-identified metadata, usage patterns, and aggregated performance data derived from your use of the Offerings
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MetaMask
provenance_date: '2026-11-10'
provider_name: MetaMask
provider_slug: metamask
slug: metamask-ai-preferences
source_date: '2026-11-10'
source_filename: metamask-ai-preferences.yml
source_heading: AI Preferences
source_page: https://metamask.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MetaMask\naid: metamask\nurl: https://metamask.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use de-identified metadata, usage patterns, and aggregated performance data derived from your use\n    of the Offerings\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You must ensure that any AI Agent deployed by you is configured to interact with the Offerings in a manner\n    that complies with the Acceptable\
  \ Use Policy in Section 13.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://metamask.com/llms.txt\n  x-probed: https://metamask.io\n"
source_yaml_url: https://artifacts.apis.io/metamask/ai-preferences/metamask-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from MetaMask's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cryptocurrency
- Wallets
- Web3
- Developer Tools
---
