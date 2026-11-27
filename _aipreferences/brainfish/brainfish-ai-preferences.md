---
api_specs:
- filename: brainfish-agents-api-openapi.yml
  format: yaml
  label: Brainfish Agents API
  slug: brainfish-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-agents-api-openapi.yml
- filename: brainfish-analytics-api-openapi.yml
  format: yaml
  label: Brainfish Analytics API
  slug: brainfish-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-analytics-api-openapi.yml
- filename: brainfish-authentication-api-openapi.yml
  format: yaml
  label: Brainfish Authentication API
  slug: brainfish-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-authentication-api-openapi.yml
- filename: brainfish-catalogs-api-openapi.yml
  format: yaml
  label: Brainfish Catalogs API
  slug: brainfish-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-catalogs-api-openapi.yml
- filename: brainfish-collections-api-openapi.yml
  format: yaml
  label: Brainfish Collections API
  slug: brainfish-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-collections-api-openapi.yml
- filename: brainfish-conversations-api-openapi.yml
  format: yaml
  label: Brainfish Conversations API
  slug: brainfish-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-conversations-api-openapi.yml
- filename: brainfish-documents-api-openapi.yml
  format: yaml
  label: Brainfish Documents API
  slug: brainfish-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-documents-api-openapi.yml
- filename: brainfish-sessions-api-openapi.yml
  format: yaml
  label: Brainfish Sessions API
  slug: brainfish-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-sessions-api-openapi.yml
- filename: brainfish-users-api-openapi.yml
  format: yaml
  label: Brainfish Users API
  slug: brainfish-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-users-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretences
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.brainfishai.com/llms.txt
    x-probed: https://www.brainfishai.com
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
name: Brainfish
provenance_date: '2026-11-09'
provider_name: Brainfish
provider_slug: brainfish
slug: brainfish-ai-preferences
source_date: '2026-11-09'
source_filename: brainfish-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.brainfishai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brainfish\naid: brainfish\nurl: https://www.brainfishai.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretences\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases\
  \ on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.brainfishai.com/llms.txt\n  x-probed: https://www.brainfishai.com\n"
source_yaml_url: https://artifacts.apis.io/brainfish/ai-preferences/brainfish-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Brainfish's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Customer Service
- Knowledge Base
- Help Desk
- Agents
- Support Automation
- Software-as-a-Service
---
