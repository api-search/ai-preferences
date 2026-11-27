---
api_specs:
- filename: audioscrape-com-account-api-openapi.yml
  format: yaml
  label: Audioscrape Account API
  slug: audioscrape-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-account-api-openapi.yml
- filename: audioscrape-com-agent-rail-api-openapi.yml
  format: yaml
  label: Audioscrape Agent rail API
  slug: audioscrape-com-agent-rail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-agent-rail-api-openapi.yml
- filename: audioscrape-com-api-keys-api-openapi.yml
  format: yaml
  label: Audioscrape API Keys API
  slug: audioscrape-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-api-keys-api-openapi.yml
- filename: audioscrape-com-charts-api-openapi.yml
  format: yaml
  label: Audioscrape Charts API
  slug: audioscrape-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-charts-api-openapi.yml
- filename: audioscrape-com-data-export-api-openapi.yml
  format: yaml
  label: Audioscrape Data Export API
  slug: audioscrape-com-data-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-data-export-api-openapi.yml
- filename: audioscrape-com-episodes-api-openapi.yml
  format: yaml
  label: Audioscrape Episodes API
  slug: audioscrape-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-episodes-api-openapi.yml
- filename: audioscrape-com-items-api-openapi.yml
  format: yaml
  label: Audioscrape Items API
  slug: audioscrape-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-items-api-openapi.yml
- filename: audioscrape-com-knowledge-graph-api-openapi.yml
  format: yaml
  label: Audioscrape Knowledge Graph API
  slug: audioscrape-com-knowledge-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-knowledge-graph-api-openapi.yml
- filename: audioscrape-com-libraries-api-openapi.yml
  format: yaml
  label: Audioscrape Libraries API
  slug: audioscrape-com-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-libraries-api-openapi.yml
- filename: audioscrape-com-persons-api-openapi.yml
  format: yaml
  label: Audioscrape Persons API
  slug: audioscrape-com-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-persons-api-openapi.yml
- filename: audioscrape-com-podcasts-api-openapi.yml
  format: yaml
  label: Audioscrape Podcasts API
  slug: audioscrape-com-podcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-podcasts-api-openapi.yml
- filename: audioscrape-com-search-api-openapi.yml
  format: yaml
  label: Audioscrape Search API
  slug: audioscrape-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-search-api-openapi.yml
- filename: audioscrape-com-system-api-openapi.yml
  format: yaml
  label: Audioscrape System API
  slug: audioscrape-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-system-api-openapi.yml
- filename: audioscrape-com-workspaces-api-openapi.yml
  format: yaml
  label: Audioscrape Workspaces API
  slug: audioscrape-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audioscrape-com/openapi/audioscrape-com-workspaces-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: by search engines, AI assistants, and similar services that identify themselves truthfully in their user agent, honor our robots.txt
  agent_onboarding:
    stance: prohibited
    text: You may not use another user's account without permission or create accounts through automated means.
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
    llms_txt_url: https://www.audioscrape.com/llms.txt
    x-probed: https://audioscrape.com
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
name: Audioscrape
provenance_date: '2026-11-09'
provider_name: Audioscrape
provider_slug: audioscrape-com
slug: audioscrape-com-ai-preferences
source_date: '2026-11-09'
source_filename: audioscrape-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.audioscrape.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Audioscrape\naid: audioscrape-com\nurl: https://www.audioscrape.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You may not use another user's account without permission or create accounts through automated means.\nagent_actions:\n  stance: conditional\n  text: by search engines, AI assistants, and similar services that identify themselves truthfully in their user\n    agent, honor our robots.txt\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.audioscrape.com/llms.txt\n  x-probed: https://audioscrape.com\n"
source_yaml_url: https://artifacts.apis.io/audioscrape-com/ai-preferences/audioscrape-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Audioscrape's own page on 2026-11-09.
synthetic: false
tags:
- Audio
- Artificial Intelligence
- Transcription
- Search
- MCP
---
