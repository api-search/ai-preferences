---
api_specs:
- filename: relaystation-ai-api-openapi.json
  format: json
  label: Relaystation Api API
  slug: relaystation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/_original/relaystation-ai-api-openapi.json
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: allowed
    text: By accessing or using the Service — including by sending a single x402-paid request with no account — you agree to these Terms.
  agent_purchases:
    stance: allowed
    text: you sign an x402 payment authorization (USDC or EURC) and send it with your request
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://api.relaystation.ai/llms.txt
    x-probed: https://relaystation.ai
  train_ai:
    stance: prohibited
    text: We do not use Customer Content to train AI models and do not sell it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: relaystation-ai
provenance_date: '2026-11-10'
provider_name: relaystation-ai
provider_slug: relaystation-ai
slug: relaystation-ai-ai-preferences
source_date: '2026-11-10'
source_filename: relaystation-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://relaystation.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: relaystation-ai\naid: relaystation-ai\nurl: https://relaystation.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Content to train AI models and do not sell it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: By accessing or using the Service — including by sending a single x402-paid request with no account — you\n    agree to these Terms.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: allowed\n  text: you sign an x402 payment authorization\
  \ (USDC or EURC) and send it with your request\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://api.relaystation.ai/llms.txt\n  x-probed: https://relaystation.ai\n"
source_yaml_url: https://artifacts.apis.io/relaystation-ai/ai-preferences/relaystation-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_purchases
summary_line: 3 quoted statements, read from relaystation-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Data-Relay
- Real-Time
- Cloud
---
