---
api_specs:
- filename: forcedream-ai-oracle-api-openapi.yml
  format: yaml
  label: ForceDream Oracle API
  slug: forcedream-ai-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forcedream-ai/openapi/forcedream-ai-oracle-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Deploying an autonomous system against the Platform in a manner intended to evade a limit, obscure the identity of the true beneficiary of a transaction, or generate volume without genuine purpose.
  agent_onboarding:
    stance: allowed
    text: The Platform is designed to be called by software acting without contemporaneous human instruction.
  agent_purchases:
    stance: allowed
    text: Any request authenticated with your credentials is your request, and you are bound by these Terms in respect of it, whether or not a person initiated it.
  ai_use:
    stance: allowed
    text: Tasks are served by inference providers including Google Vertex AI, Anthropic, OpenAI
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://forcedream.ai/llms.txt
    x-probed: https://forcedream.ai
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
name: ForceDream
provenance_date: '2026-11-09'
provider_name: ForceDream
provider_slug: forcedream-ai
slug: forcedream-ai-ai-preferences
source_date: '2026-11-09'
source_filename: forcedream-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.forcedream.com/terms/index.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ForceDream\naid: forcedream-ai\nurl: https://www.forcedream.com/terms/index.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Tasks are served by inference providers including Google Vertex AI, Anthropic, OpenAI\nagent_onboarding:\n  stance: allowed\n  text: The Platform is designed to be called by software acting without contemporaneous human instruction.\nagent_actions:\n  stance: conditional\n  text: Deploying an autonomous system against the Platform in a manner intended to evade a limit, obscure\
  \ the identity\n    of the true beneficiary of a transaction, or generate volume without genuine purpose.\nagent_purchases:\n  stance: allowed\n  text: Any request authenticated with your credentials is your request, and you are bound by these Terms in respect\n    of it, whether or not a person initiated it.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://forcedream.ai/llms.txt\n  x-probed: https://forcedream.ai\n"
source_yaml_url: https://artifacts.apis.io/forcedream-ai/ai-preferences/forcedream-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from ForceDream's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Agent Marketplace
- MCP
- A2A
- Cryptographic Proofs
- AI Inference Routing
- Agentic Payments
- Agentic Commerce
- Agent-Native
- United Kingdom
---
