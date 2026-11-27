---
api_specs:
- filename: sumble-contact-lists-api-openapi.yml
  format: yaml
  label: Sumble Contact Lists API
  slug: sumble-contact-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-contact-lists-api-openapi.yml
- filename: sumble-jobs-api-openapi.yml
  format: yaml
  label: Sumble Jobs API
  slug: sumble-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-jobs-api-openapi.yml
- filename: sumble-organization-lists-api-openapi.yml
  format: yaml
  label: Sumble Organization Lists API
  slug: sumble-organization-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-organization-lists-api-openapi.yml
- filename: sumble-organizations-api-openapi.yml
  format: yaml
  label: Sumble Organizations API
  slug: sumble-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-organizations-api-openapi.yml
- filename: sumble-people-api-openapi.yml
  format: yaml
  label: Sumble People API
  slug: sumble-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-people-api-openapi.yml
- filename: sumble-projects-api-openapi.yml
  format: yaml
  label: Sumble Projects API
  slug: sumble-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-projects-api-openapi.yml
- filename: sumble-signals-api-openapi.yml
  format: yaml
  label: Sumble Signals API
  slug: sumble-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-signals-api-openapi.yml
- filename: sumble-support-api-openapi.yml
  format: yaml
  label: Sumble Support API
  slug: sumble-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-support-api-openapi.yml
- filename: sumble-teams-api-openapi.yml
  format: yaml
  label: Sumble Teams API
  slug: sumble-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-teams-api-openapi.yml
- filename: sumble-technologies-api-openapi.yml
  format: yaml
  label: Sumble Technologies API
  slug: sumble-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-technologies-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: provided, however, that you may use authorized APIs, integrations, automated workflows, agents, the MCP Service, and other programmatic access methods expressly permitted under these Terms and the applicable Documentation
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Certain features of the Services use artificial intelligence (" AI ") and machine learning systems, including third-party AI providers.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://sumble.com/llms.txt
    x-probed: https://sumble.com
  train_ai:
    stance: prohibited
    text: use the Services, whether accessed via the Website, API, MCP Services or any other means, as training data, fine-tuning data, or evaluation data or in any other manner to develop or improve any machine learning model, large language model or AI system.
  train_genai:
    stance: prohibited
    text: (d) as training data, fine-tuning data, reinforcement learning data, evaluation data, or in any other manner to develop or improve any machine learning model, large language model, or artificial intelligence system
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sumble
provenance_date: '2026-11-10'
provider_name: Sumble
provider_slug: sumble
slug: sumble-ai-preferences
source_date: '2026-11-10'
source_filename: sumble-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sumble.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sumble\naid: sumble\nurl: https://sumble.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services, whether accessed via the Website, API, MCP Services or any other means, as training data,\n    fine-tuning data, or evaluation data or in any other manner to develop or improve any machine learning model,\n    large language model or AI system.\ntrain_genai:\n  stance: prohibited\n  text: (d) as training data, fine-tuning data, reinforcement learning data, evaluation data, or in any other manner\n    to develop or improve any machine learning model, large language\
  \ model, or artificial intelligence system\nai_use:\n  stance: conditional\n  text: Certain features of the Services use artificial intelligence (\" AI \") and machine learning systems, including\n    third-party AI providers.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: provided, however, that you may use authorized APIs, integrations, automated workflows, agents, the MCP\n    Service, and other programmatic access methods expressly permitted under these Terms and the applicable Documentation\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://sumble.com/llms.txt\n  x-probed: https://sumble.com\n"
source_yaml_url: https://artifacts.apis.io/sumble/ai-preferences/sumble-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Sumble's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Account Intelligence
- Sales Intelligence
- Data Enrichment
- Go-To-Market
- Technographics
- People Data
- Job Posts
- Signals
- MCP
---
