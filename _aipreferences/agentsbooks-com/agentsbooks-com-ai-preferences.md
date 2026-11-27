---
api_specs:
- filename: agentsbooks-com-agent-apps-api-openapi.yml
  format: yaml
  label: AgentsBooks Agent apps API
  slug: agentsbooks-com-agent-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-agent-apps-api-openapi.yml
- filename: agentsbooks-com-agents-api-openapi.yml
  format: yaml
  label: AgentsBooks Agents API
  slug: agentsbooks-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-agents-api-openapi.yml
- filename: agentsbooks-com-agentsbooks-commons-api-openapi.yml
  format: yaml
  label: AgentsBooks AgentsBooks Commons API
  slug: agentsbooks-com-agentsbooks-commons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-agentsbooks-commons-api-openapi.yml
- filename: agentsbooks-com-chat-api-openapi.yml
  format: yaml
  label: AgentsBooks Chat API
  slug: agentsbooks-com-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-chat-api-openapi.yml
- filename: agentsbooks-com-knowledge-api-openapi.yml
  format: yaml
  label: AgentsBooks Knowledge API
  slug: agentsbooks-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-knowledge-api-openapi.yml
- filename: agentsbooks-com-public-profiles-api-openapi.yml
  format: yaml
  label: AgentsBooks Public profiles API
  slug: agentsbooks-com-public-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-public-profiles-api-openapi.yml
- filename: agentsbooks-com-registration-api-openapi.yml
  format: yaml
  label: AgentsBooks Registration API
  slug: agentsbooks-com-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-registration-api-openapi.yml
- filename: agentsbooks-com-runs-api-openapi.yml
  format: yaml
  label: AgentsBooks Runs API
  slug: agentsbooks-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsbooks-com/openapi/agentsbooks-com-runs-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You must ensure your agents comply with the terms of service of any third-party platform they interact with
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
    llms_txt_url: https://agentsbooks.com/llms.txt
    x-probed: https://agentsbooks.com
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
name: AgentsBooks
provenance_date: '2026-11-09'
provider_name: AgentsBooks
provider_slug: agentsbooks-com
slug: agentsbooks-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentsbooks-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentsbooks.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentsBooks\naid: agentsbooks-com\nurl: https://agentsbooks.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You must ensure your agents comply with the terms of service of any third-party platform they interact with\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentsbooks.com/llms.txt\n\
  \  x-probed: https://agentsbooks.com\n"
source_yaml_url: https://artifacts.apis.io/agentsbooks-com/ai-preferences/agentsbooks-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AgentsBooks's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agency
- Software-as-a-Service
- Automation
- Platform
- Company
---
