---
api_specs:
- filename: builderforce-ai-openapi-generated.yml
  format: yaml
  label: Builderforce.ai API
  slug: builderforce-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builderforce-ai/openapi/_ae-authored/builderforce-ai-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: systematically extract the Service to build a competing service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: At your direction, software agents may analyze repositories and connected sources, generate or modify code and content, call tools, communicate with third-party systems, and create tickets or pull requests.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://builderforce.ai
  train_ai:
    stance: conditional
    text: We do not use Customer Content to train generalized AI models for other customers unless you separately and expressly opt in.
  train_genai:
    stance: conditional
    text: We do not use Customer Content to train generalized AI models for other customers unless you separately and expressly opt in.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Builderforce.ai
provenance_date: '2026-11-09'
provider_name: Builderforce.ai
provider_slug: builderforce-ai
slug: builderforce-ai-ai-preferences
source_date: '2026-11-09'
source_filename: builderforce-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://builderforce.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Builderforce.ai\naid: builderforce-ai\nurl: https://builderforce.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use Customer Content to train generalized AI models for other customers unless you separately\n    and expressly opt in.\ntrain_genai:\n  stance: conditional\n  text: We do not use Customer Content to train generalized AI models for other customers unless you separately\n    and expressly opt in.\nai_use:\n  stance: allowed\n  text: At your direction, software agents may analyze repositories and connected sources, generate or modify code\n    and content,\
  \ call tools, communicate with third-party systems, and create tickets or pull requests.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: systematically extract the Service to build a competing service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://builderforce.ai\n"
source_yaml_url: https://artifacts.apis.io/builderforce-ai/ai-preferences/builderforce-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Builderforce.ai's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Low-Code
- Marketplace
- Governance
---
