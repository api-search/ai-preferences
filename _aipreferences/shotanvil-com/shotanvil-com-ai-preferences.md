---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: allowed
    text: AI agents may instead pay per call via the x402 protocol, with no account or signup required.
  agent_purchases:
    stance: allowed
    text: AI agents may instead pay per call via the x402 protocol, with no account or signup required.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://shotanvil.com/llms.txt
    x-probed: https://shotanvil.com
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
name: shotanvil-com
provenance_date: '2026-11-10'
provider_name: shotanvil-com
provider_slug: shotanvil-com
slug: shotanvil-com-ai-preferences
source_date: '2026-11-10'
source_filename: shotanvil-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://shotanvil.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: shotanvil-com\naid: shotanvil-com\nurl: https://shotanvil.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: AI agents may instead pay per call via the x402 protocol, with no account or signup required.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: allowed\n  text: AI agents may instead pay per call via the x402 protocol, with no account or signup required.\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://shotanvil.com/llms.txt\n  x-probed: https://shotanvil.com\n"
source_yaml_url: https://artifacts.apis.io/shotanvil-com/ai-preferences/shotanvil-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_purchases
summary_line: 2 quoted statements, read from shotanvil-com's own page on 2026-11-10.
synthetic: false
tags:
- API Management
- Integration
- Enterprise
- Security
- Scalability
---
