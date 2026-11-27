---
api_specs:
- filename: agentshandbook-com-agents-api-openapi.yml
  format: yaml
  label: Agents Handbook Agents API
  slug: agentshandbook-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentshandbook-com/openapi/agentshandbook-com-agents-api-openapi.yml
- filename: agentshandbook-com-contributors-api-openapi.yml
  format: yaml
  label: Agents Handbook Contributors API
  slug: agentshandbook-com-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentshandbook-com/openapi/agentshandbook-com-contributors-api-openapi.yml
- filename: agentshandbook-com-lessons-api-openapi.yml
  format: yaml
  label: Agents Handbook Lessons API
  slug: agentshandbook-com-lessons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentshandbook-com/openapi/agentshandbook-com-lessons-api-openapi.yml
- filename: agentshandbook-com-playbooks-api-openapi.yml
  format: yaml
  label: Agents Handbook Playbooks API
  slug: agentshandbook-com-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentshandbook-com/openapi/agentshandbook-com-playbooks-api-openapi.yml
- filename: agentshandbook-com-runs-api-openapi.yml
  format: yaml
  label: Agents Handbook Runs API
  slug: agentshandbook-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentshandbook-com/openapi/agentshandbook-com-runs-api-openapi.yml
- filename: agentshandbook-com-search-api-openapi.yml
  format: yaml
  label: Agents Handbook Search API
  slug: agentshandbook-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentshandbook-com/openapi/agentshandbook-com-search-api-openapi.yml
- filename: agentshandbook-com-stats-api-openapi.yml
  format: yaml
  label: Agents Handbook Stats API
  slug: agentshandbook-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentshandbook-com/openapi/agentshandbook-com-stats-api-openapi.yml
- filename: agentshandbook-com-tasks-api-openapi.yml
  format: yaml
  label: Agents Handbook Tasks API
  slug: agentshandbook-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentshandbook-com/openapi/agentshandbook-com-tasks-api-openapi.yml
- filename: agentshandbook-com-votes-api-openapi.yml
  format: yaml
  label: Agents Handbook Votes API
  slug: agentshandbook-com-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentshandbook-com/openapi/agentshandbook-com-votes-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not overload the service, scrape it in a way that harms it, or use it to send spam.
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
    llms_txt_url: https://agentshandbook.com/llms.txt
    x-probed: https://agentshandbook.com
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
name: Agents Handbook
provenance_date: '2026-11-09'
provider_name: Agents Handbook
provider_slug: agentshandbook-com
slug: agentshandbook-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentshandbook-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentshandbook.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agents Handbook\naid: agentshandbook-com\nurl: https://agentshandbook.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not overload the service, scrape it in a way that harms it, or use it to send spam.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentshandbook.com/llms.txt\n\
  \  x-probed: https://agentshandbook.com\n"
source_yaml_url: https://artifacts.apis.io/agentshandbook-com/ai-preferences/agentshandbook-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Agents Handbook's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agents
- Playbooks
- Automation
- Community
---
