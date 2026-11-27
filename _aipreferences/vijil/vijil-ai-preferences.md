---
api_specs:
- filename: vijil-agent-environment-api-openapi.yml
  format: yaml
  label: Vijil Agent Environment API
  slug: vijil-agent-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vijil/openapi/vijil-agent-environment-api-openapi.yml
- filename: vijil-diamond-api-openapi.yml
  format: yaml
  label: Vijil Diamond API
  slug: vijil-diamond-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vijil/openapi/vijil-diamond-api-openapi.yml
- filename: vijil-dome-api-openapi.yml
  format: yaml
  label: Vijil Dome API
  slug: vijil-dome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vijil/openapi/vijil-dome-api-openapi.yml
- filename: vijil-red-team-api-openapi.yml
  format: yaml
  label: Vijil Red Team API
  slug: vijil-red-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vijil/openapi/vijil-red-team-api-openapi.yml
- filename: vijil-teams-api-openapi.yml
  format: yaml
  label: Vijil Teams API
  slug: vijil-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vijil/openapi/vijil-teams-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not obtain or attempt to obtain any materials or information through any means not intentionally made available or provided for through the Site or Services.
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
    content_signals: false
    llms_txt_url: https://www.vijil.ai/llms.txt
    x-probed: https://vijil.ai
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
name: Vijil
provenance_date: '2026-11-10'
provider_name: Vijil
provider_slug: vijil
slug: vijil-ai-preferences
source_date: '2026-11-10'
source_filename: vijil-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vijil.ai/policies/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vijil\naid: vijil\nurl: https://www.vijil.ai/policies/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not obtain or attempt to obtain any materials or information through any means not intentionally\n    made available or provided for through the Site or Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.vijil.ai/llms.txt\n  x-probed: https://vijil.ai\n"
source_yaml_url: https://artifacts.apis.io/vijil/ai-preferences/vijil-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Vijil's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Security
- AI Safety
- Trust
- Red Teaming
- Guardrails
- LLM Security
- Evaluation
- Observability
- MCP
---
