---
api_specs:
- filename: abloatai-branches-api-openapi.yml
  format: yaml
  label: Ablo Branches API
  slug: ablo-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-branches-api-openapi.yml
- filename: abloatai-claims-api-openapi.yml
  format: yaml
  label: Ablo Claims API
  slug: ablo-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-claims-api-openapi.yml
- filename: abloatai-commits-api-openapi.yml
  format: yaml
  label: Ablo Commits API
  slug: ablo-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-commits-api-openapi.yml
- filename: abloatai-credentials-api-openapi.yml
  format: yaml
  label: Ablo Credentials API
  slug: ablo-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-credentials-api-openapi.yml
- filename: abloatai-logs-api-openapi.yml
  format: yaml
  label: Ablo Logs API
  slug: ablo-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-logs-api-openapi.yml
- filename: abloatai-models-api-openapi.yml
  format: yaml
  label: Ablo Models API
  slug: ablo-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-models-api-openapi.yml
- filename: abloatai-schema-api-openapi.yml
  format: yaml
  label: Ablo Schema API
  slug: ablo-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-schema-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.abloatai.com/llms.txt
    x-probed: https://www.abloatai.com
  train_ai:
    stance: prohibited
    text: Ablo will not use Subscriber's Confidential Information to train generative or base AI models, nor will it allow its subcontractors to do so, unless agreed upon separately in writing.
  train_genai:
    stance: prohibited
    text: Ablo will not use Subscriber's Confidential Information to train generative or base AI models, nor will it allow its subcontractors to do so, unless agreed upon separately in writing.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ablo
provenance_date: '2026-11-09'
provider_name: Ablo
provider_slug: abloatai
slug: abloatai-ai-preferences
source_date: '2026-11-09'
source_filename: abloatai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.abloatai.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ablo\naid: abloatai\nurl: https://www.abloatai.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Ablo will not use Subscriber's Confidential Information to train generative or base AI models, nor will\n    it allow its subcontractors to do so, unless agreed upon separately in writing.\ntrain_genai:\n  stance: prohibited\n  text: Ablo will not use Subscriber's Confidential Information to train generative or base AI models, nor will\n    it allow its subcontractors to do so, unless agreed upon separately in writing.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.abloatai.com/llms.txt\n  x-probed: https://www.abloatai.com\n"
source_yaml_url: https://artifacts.apis.io/abloatai/ai-preferences/abloatai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Ablo's own page on 2026-11-09.
synthetic: false
tags:
- Agent Infrastructure
- Multi‑Agent Coordination
- concurrency-control
- State Management
- Database
- PostgreSQL
- Real-time Sync
- MCP
- Developer Tools
- backend-infrastructure
---
