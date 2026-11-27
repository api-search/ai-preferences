---
api_specs:
- filename: antimetal-artifacts-api-openapi.yml
  format: yaml
  label: Antimetal Artifacts API
  slug: antimetal-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antimetal/openapi/antimetal-artifacts-api-openapi.yml
- filename: antimetal-issues-api-openapi.yml
  format: yaml
  label: Antimetal Issues API
  slug: antimetal-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antimetal/openapi/antimetal-issues-api-openapi.yml
- filename: antimetal-query-api-openapi.yml
  format: yaml
  label: Antimetal Query API
  slug: antimetal-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antimetal/openapi/antimetal-query-api-openapi.yml
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://antimetal.com/llms.txt
    x-probed: https://www.antimetal.com
  train_ai:
    stance: allowed
    text: including to train, develop, enhance, evolve and improve its AI models and algorithms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Antimetal
provenance_date: '2026-11-09'
provider_name: Antimetal
provider_slug: antimetal
slug: antimetal-ai-preferences
source_date: '2026-11-09'
source_filename: antimetal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://antimetal.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Antimetal\naid: antimetal\nurl: https://antimetal.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: including to train, develop, enhance, evolve and improve its AI models and algorithms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://antimetal.com/llms.txt\n  x-probed: https://www.antimetal.com\n"
source_yaml_url: https://artifacts.apis.io/antimetal/ai-preferences/antimetal-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Antimetal's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Observability
- Incident Management
- Site Reliability Engineering
- Artificial Intelligence
- Agents
- DevOps
- Cloud Infrastructure
- Kubernetes
- Root Cause Analysis
- MCP
- A2A
---
