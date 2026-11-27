---
api_specs:
- filename: bridgenode-cc-models-api-openapi.yml
  format: yaml
  label: BridgeNode Models API
  slug: bridgenode-cc-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridgenode-cc/openapi/bridgenode-cc-models-api-openapi.yml
- filename: bridgenode-cc-chat-completions-api-openapi.yml
  format: yaml
  label: BridgeNode Chat Completions API
  slug: bridgenode-cc-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridgenode-cc/openapi/bridgenode-cc-chat-completions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use the service for unlawful purposes, to probe or attack the infrastructure, or to resell access in a way that violates these terms.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: Each request is paid per use with USDC on Solana through the x402 payment protocol.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bridgenode.cc/llms.txt
    x-probed: https://bridgenode.cc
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
name: BridgeNode
provenance_date: '2026-11-09'
provider_name: BridgeNode
provider_slug: bridgenode-cc
slug: bridgenode-cc-ai-preferences
source_date: '2026-11-09'
source_filename: bridgenode-cc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bridgenode.cc/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BridgeNode\naid: bridgenode-cc\nurl: https://bridgenode.cc/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use the service for unlawful purposes, to probe or attack the infrastructure, or to resell\n    access in a way that violates these terms.\nagent_purchases:\n  stance: allowed\n  text: Each request is paid per use with USDC on Solana through the x402 payment protocol.\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bridgenode.cc/llms.txt\n  x-probed: https://bridgenode.cc\n"
source_yaml_url: https://artifacts.apis.io/bridgenode-cc/ai-preferences/bridgenode-cc-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from BridgeNode's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Inference
- Payments
- Solana
- OpenAI-Compatible
---
