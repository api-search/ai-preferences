---
api_specs:
- filename: chieflab-io-connectors-api-openapi.yml
  format: yaml
  label: ChiefLab Connectors API
  slug: chieflab-io-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-connectors-api-openapi.yml
- filename: chieflab-io-gtm-api-openapi.yml
  format: yaml
  label: ChiefLab GTM API
  slug: chieflab-io-gtm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-gtm-api-openapi.yml
- filename: chieflab-io-mcp-api-openapi.yml
  format: yaml
  label: ChiefLab MCP API
  slug: chieflab-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-mcp-api-openapi.yml
- filename: chieflab-io-public-api-openapi.yml
  format: yaml
  label: ChiefLab Public API
  slug: chieflab-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-public-api-openapi.yml
- filename: chieflab-io-runs-api-openapi.yml
  format: yaml
  label: ChiefLab Runs API
  slug: chieflab-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-runs-api-openapi.yml
- filename: chieflab-io-workspace-api-openapi.yml
  format: yaml
  label: ChiefLab Workspace API
  slug: chieflab-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-workspace-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: ChiefLab does not auto-publish, auto-send, or auto-charge anything without an explicit per-action approval through a signed reviewUrl.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: ChiefLab does not auto-publish, auto-send, or auto-charge anything without an explicit per-action approval through a signed reviewUrl.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://chieflab.io/llms.txt
    x-probed: https://chieflab.io
  train_ai:
    stance: prohibited
    text: We do not train models on your inputs.
  train_genai:
    stance: prohibited
    text: We do not train models on your inputs.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ChiefLab
provenance_date: '2026-11-09'
provider_name: ChiefLab
provider_slug: chieflab-io
slug: chieflab-io-ai-preferences
source_date: '2026-11-09'
source_filename: chieflab-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chieflab.io/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ChiefLab\naid: chieflab-io\nurl: https://chieflab.io/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train models on your inputs.\ntrain_genai:\n  stance: prohibited\n  text: We do not train models on your inputs.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: ChiefLab does not auto-publish, auto-send, or auto-charge anything without an explicit per-action approval\n    through a signed reviewUrl.\nagent_purchases:\n  stance: conditional\n  text: ChiefLab does not auto-publish,\
  \ auto-send, or auto-charge anything without an explicit per-action approval\n    through a signed reviewUrl.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://chieflab.io/llms.txt\n  x-probed: https://chieflab.io\n"
source_yaml_url: https://artifacts.apis.io/chieflab-io/ai-preferences/chieflab-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from ChiefLab's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Growth Marketing
- MCP
- Product Launch
- Marketing Automation
- Approval Workflows
- Developer Tools
---
