---
api_specs:
- filename: agent402-tools-api-openapi.json
  format: json
  label: 'Agent402: 500+ pay-per-call tools for AI agents over x402 + MPP Api API'
  slug: agent402-500-pay-per-call-tools-for-ai-agents-over-x402-mpp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent402-tools/openapi/_original/agent402-tools-api-openapi.json
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Don't attempt to bypass rate limits, payment, or the proof-of-work gate, or to disrupt availability for others.
  agent_onboarding:
    stance: allowed
    text: No account. Access is by paying per call
  agent_purchases:
    stance: allowed
    text: including programmatically via the x402 payment protocol or the MCP connector, you agree to these terms
  ai_use:
    stance: conditional
    text: Traffic through the AI gateway is also subject to the usage policies of the upstream model providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agent402.tools/llms.txt
    x-probed: https://agent402.tools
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
name: Agent402 Tools
provenance_date: '2026-11-09'
provider_name: Agent402 Tools
provider_slug: agent402-tools
slug: agent402-tools-ai-preferences
source_date: '2026-11-09'
source_filename: agent402-tools-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agent402.tools/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent402 Tools\naid: agent402-tools\nurl: https://agent402.tools/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Traffic through the AI gateway is also subject to the usage policies of the upstream model providers\nagent_onboarding:\n  stance: allowed\n  text: No account. Access is by paying per call\nagent_actions:\n  stance: conditional\n  text: Don't attempt to bypass rate limits, payment, or the proof-of-work gate, or to disrupt availability for\n    others.\nagent_purchases:\n  stance:\
  \ allowed\n  text: including programmatically via the x402 payment protocol or the MCP connector, you agree to these terms\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agent402.tools/llms.txt\n  x-probed: https://agent402.tools\n"
source_yaml_url: https://artifacts.apis.io/agent402-tools/ai-preferences/agent402-tools-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Agent402 Tools's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketplace
- Tools
- Pay-per-call
- Integration
---
