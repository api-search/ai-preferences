---
api_specs:
- filename: zerowidth-ai-caliper-api-openapi.yml
  format: yaml
  label: zerowidth-ai Caliper API
  slug: zerowidth-ai-caliper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-caliper-api-openapi.yml
- filename: zerowidth-ai-flows-api-openapi.yml
  format: yaml
  label: zerowidth-ai Flows API
  slug: zerowidth-ai-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-flows-api-openapi.yml
- filename: zerowidth-ai-knowledge-bases-api-openapi.yml
  format: yaml
  label: zerowidth-ai Knowledge Bases API
  slug: zerowidth-ai-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-knowledge-bases-api-openapi.yml
- filename: zerowidth-ai-ledger-api-openapi.yml
  format: yaml
  label: zerowidth-ai Ledger API
  slug: zerowidth-ai-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-ledger-api-openapi.yml
- filename: zerowidth-ai-shims-api-openapi.yml
  format: yaml
  label: zerowidth-ai Shims API
  slug: zerowidth-ai-shims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-shims-api-openapi.yml
- filename: zerowidth-ai-tasks-api-openapi.yml
  format: yaml
  label: zerowidth-ai Tasks API
  slug: zerowidth-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-tasks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI Outputs are yours to use subject to the underlying model provider's own terms — when you've configured a provider, its terms govern that provider's outputs.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://zerowidth.ai/llms.txt
    x-probed: https://zerowidth.ai
  train_ai:
    stance: conditional
    text: You may not use AI Outputs from the services to train or fine-tune competing AI models without our prior written permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: zerowidth-ai
provenance_date: '2026-11-10'
provider_name: zerowidth-ai
provider_slug: zerowidth-ai
slug: zerowidth-ai-ai-preferences
source_date: '2026-11-10'
source_filename: zerowidth-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zerowidth.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: zerowidth-ai\naid: zerowidth-ai\nurl: https://zerowidth.ai/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You may not use AI Outputs from the services to train or fine-tune competing AI models without our prior\n    written permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI Outputs are yours to use subject to the underlying model provider's own terms — when you've configured\n    a provider, its terms govern that provider's outputs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n\
  \  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://zerowidth.ai/llms.txt\n  x-probed: https://zerowidth.ai\n"
source_yaml_url: https://artifacts.apis.io/zerowidth-ai/ai-preferences/zerowidth-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from zerowidth-ai's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Consulting
- Software-as-a-Service
- Platform
---
