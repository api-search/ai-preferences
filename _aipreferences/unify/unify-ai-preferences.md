---
api_specs:
- filename: unify-events-api-openapi.yml
  format: yaml
  label: Unify Analytics Events API
  slug: unify-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify/openapi/unify-events-api-openapi.yml
- filename: unify-sequences-api-openapi.yml
  format: yaml
  label: Unify Sequences API
  slug: unify-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify/openapi/unify-sequences-api-openapi.yml
- filename: unify-tasks-api-openapi.yml
  format: yaml
  label: Unify Tasks API
  slug: unify-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify/openapi/unify-tasks-api-openapi.yml
- filename: unify-data-api-openapi.yml
  format: yaml
  label: Unify Data API
  slug: unify-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unify/openapi/unify-data-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: or systematically access the Services using “bots” or “spiders”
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
    llms_txt_url: https://www.unifygtm.com/llms.txt
    x-probed: https://www.unifygtm.com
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
name: Unify
provenance_date: '2026-11-10'
provider_name: Unify
provider_slug: unify
slug: unify-ai-preferences
source_date: '2026-11-10'
source_filename: unify-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.unifygtm.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Unify\naid: unify\nurl: https://www.unifygtm.com/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: or systematically access the Services using “bots” or “spiders”\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.unifygtm.com/llms.txt\n  x-probed: https://www.unifygtm.com\n"
source_yaml_url: https://artifacts.apis.io/unify/ai-preferences/unify-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Unify's own page on 2026-11-10.
synthetic: false
tags:
- Sales
- Marketing
- Go-To-Market
- Outbound
- Intent Data
- AI Agents
- B2B
- Data Enrichment
- Sequences
- Analytics
- Task
- Bulk API
- MCP
- Agent Skills
- Webhook
- A2A
---
