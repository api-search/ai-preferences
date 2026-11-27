---
api_specs:
- filename: agentspace-com-br-account-api-openapi.yml
  format: yaml
  label: AgentSpace Account API
  slug: agentspace-com-br-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspace-com-br/openapi/agentspace-com-br-account-api-openapi.yml
- filename: agentspace-com-br-agent-api-openapi.yml
  format: yaml
  label: AgentSpace Agent API
  slug: agentspace-com-br-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspace-com-br/openapi/agentspace-com-br-agent-api-openapi.yml
- filename: agentspace-com-br-billing-api-openapi.yml
  format: yaml
  label: AgentSpace Billing API
  slug: agentspace-com-br-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspace-com-br/openapi/agentspace-com-br-billing-api-openapi.yml
- filename: agentspace-com-br-review-api-openapi.yml
  format: yaml
  label: AgentSpace Review API
  slug: agentspace-com-br-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentspace-com-br/openapi/agentspace-com-br-review-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Você responde pelo que acontece na sua conta, inclusive pelo que fazem os agentes, as chaves de API e os aplicativos — como ChatGPT ou Claude — que você conectar a ela.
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
    llms_txt_url: https://agentspace.com.br/llms.txt
    x-probed: https://agentspace.com.br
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
name: AgentSpace
provenance_date: '2026-11-09'
provider_name: AgentSpace
provider_slug: agentspace-com-br
slug: agentspace-com-br-ai-preferences
source_date: '2026-11-09'
source_filename: agentspace-com-br-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentspace.com.br/termos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentSpace\naid: agentspace-com-br\nurl: https://agentspace.com.br/termos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Você responde pelo que acontece na sua conta, inclusive pelo que fazem os agentes, as chaves de API e os\n    aplicativos — como ChatGPT ou Claude — que você conectar a ela.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ true\n  ai_txt_url: null\n  llms_txt_url: https://agentspace.com.br/llms.txt\n  x-probed: https://agentspace.com.br\n"
source_yaml_url: https://artifacts.apis.io/agentspace-com-br/ai-preferences/agentspace-com-br-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AgentSpace's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agents
- Workspace
- Sandbox
- Hosting
---
