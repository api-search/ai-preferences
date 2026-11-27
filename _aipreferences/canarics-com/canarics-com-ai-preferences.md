---
api_specs:
- filename: canarics-com-agents-api-openapi.yml
  format: yaml
  label: canarics-com Agents API
  slug: canarics-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-agents-api-openapi.yml
- filename: canarics-com-callbacks-api-openapi.yml
  format: yaml
  label: canarics-com Callbacks API
  slug: canarics-com-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-callbacks-api-openapi.yml
- filename: canarics-com-calls-api-openapi.yml
  format: yaml
  label: canarics-com Calls API
  slug: canarics-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-calls-api-openapi.yml
- filename: canarics-com-campaigns-api-openapi.yml
  format: yaml
  label: canarics-com Campaigns API
  slug: canarics-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-campaigns-api-openapi.yml
- filename: canarics-com-canarics-api-for-ai-agents-api-openapi.yml
  format: yaml
  label: canarics-com Canarics API For AI Agents API
  slug: canarics-com-canarics-api-for-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-canarics-api-for-ai-agents-api-openapi.yml
- filename: canarics-com-contacts-api-openapi.yml
  format: yaml
  label: canarics-com Contacts API
  slug: canarics-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-contacts-api-openapi.yml
- filename: canarics-com-conversations-api-openapi.yml
  format: yaml
  label: canarics-com Conversations API
  slug: canarics-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-conversations-api-openapi.yml
- filename: canarics-com-demo-call-api-openapi.yml
  format: yaml
  label: canarics-com Demo Call API
  slug: canarics-com-demo-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-demo-call-api-openapi.yml
- filename: canarics-com-mcp-api-openapi.yml
  format: yaml
  label: canarics-com MCP API
  slug: canarics-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-mcp-api-openapi.yml
- filename: canarics-com-me-api-openapi.yml
  format: yaml
  label: canarics-com Me API
  slug: canarics-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-me-api-openapi.yml
- filename: canarics-com-signup-api-openapi.yml
  format: yaml
  label: canarics-com Signup API
  slug: canarics-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-signup-api-openapi.yml
- filename: canarics-com-tools-api-openapi.yml
  format: yaml
  label: canarics-com Tools API
  slug: canarics-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-tools-api-openapi.yml
- filename: canarics-com-upgrade-api-openapi.yml
  format: yaml
  label: canarics-com Upgrade API
  slug: canarics-com-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-upgrade-api-openapi.yml
- filename: canarics-com-usage-api-openapi.yml
  format: yaml
  label: canarics-com Usage API
  slug: canarics-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canarics-com/openapi/canarics-com-usage-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We reserve the right to suspend accounts that exhibit patterns of abuse, such as automated robocalling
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
    llms_txt_url: https://canarics.com/llms.txt
    x-probed: https://canarics.com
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
name: canarics-com
provenance_date: '2026-11-09'
provider_name: canarics-com
provider_slug: canarics-com
slug: canarics-com-ai-preferences
source_date: '2026-11-09'
source_filename: canarics-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://canarics.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: canarics-com\naid: canarics-com\nurl: https://canarics.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We reserve the right to suspend accounts that exhibit patterns of abuse, such as automated robocalling\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://canarics.com/llms.txt\n\
  \  x-probed: https://canarics.com\n"
source_yaml_url: https://artifacts.apis.io/canarics-com/ai-preferences/canarics-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from canarics-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Voice
- Sales Intelligence
- Enterprise
---
