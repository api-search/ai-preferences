---
api_specs:
- filename: teamohana-discovery-api-openapi.yml
  format: yaml
  label: TeamOhana Discovery API
  slug: teamohana-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamohana/openapi/teamohana-discovery-api-openapi.yml
- filename: teamohana-headcount-api-openapi.yml
  format: yaml
  label: TeamOhana Headcount API
  slug: teamohana-headcount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamohana/openapi/teamohana-headcount-api-openapi.yml
- filename: teamohana-scenario-api-openapi.yml
  format: yaml
  label: TeamOhana Scenario API
  slug: teamohana-scenario-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamohana/openapi/teamohana-scenario-api-openapi.yml
- filename: teamohana-scim-api-openapi.yml
  format: yaml
  label: TeamOhana SCIM API
  slug: teamohana-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamohana/openapi/teamohana-scim-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not access the Site through automated or non-human means, whether through a bot, script, or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pre-tenses.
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
    llms_txt_url: https://www.teamohana.com/llms.txt
    x-probed: https://teamohana.com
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
name: TeamOhana
provenance_date: '2026-11-10'
provider_name: TeamOhana
provider_slug: teamohana
slug: teamohana-ai-preferences
source_date: '2026-11-10'
source_filename: teamohana-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.teamohana.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TeamOhana\naid: teamohana\nurl: https://www.teamohana.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pre-tenses.\nagent_actions:\n  stance: prohibited\n  text: You will not access the Site through automated or non-human means, whether through a bot, script, or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.teamohana.com/llms.txt\n  x-probed: https://teamohana.com\n"
source_yaml_url: https://artifacts.apis.io/teamohana/ai-preferences/teamohana-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from TeamOhana's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Human Resources
- Headcount Management
- Headcount Planning
- Workforce Planning
- Talent Acquisition
- Finance
- SCIM
- Software-as-a-Service
---
