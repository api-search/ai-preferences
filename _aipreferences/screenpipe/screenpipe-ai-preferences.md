---
api_specs:
- filename: screenpipe-activity-api-openapi.yml
  format: yaml
  label: Screenpipe Activity API
  slug: screenpipe-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-activity-api-openapi.yml
- filename: screenpipe-audio-api-openapi.yml
  format: yaml
  label: Screenpipe Audio API
  slug: screenpipe-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-audio-api-openapi.yml
- filename: screenpipe-cloud-archive-api-openapi.yml
  format: yaml
  label: Screenpipe Cloud Archive API
  slug: screenpipe-cloud-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-cloud-archive-api-openapi.yml
- filename: screenpipe-cloud-sync-api-openapi.yml
  format: yaml
  label: Screenpipe Cloud Sync API
  slug: screenpipe-cloud-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-cloud-sync-api-openapi.yml
- filename: screenpipe-data-management-api-openapi.yml
  format: yaml
  label: Screenpipe Data Management API
  slug: screenpipe-data-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-data-management-api-openapi.yml
- filename: screenpipe-data-retention-api-openapi.yml
  format: yaml
  label: Screenpipe Data Retention API
  slug: screenpipe-data-retention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-data-retention-api-openapi.yml
- filename: screenpipe-database-api-openapi.yml
  format: yaml
  label: Screenpipe Database API
  slug: screenpipe-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-database-api-openapi.yml
- filename: screenpipe-elements-api-openapi.yml
  format: yaml
  label: Screenpipe Elements API
  slug: screenpipe-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-elements-api-openapi.yml
- filename: screenpipe-experimental-api-openapi.yml
  format: yaml
  label: Screenpipe Experimental API
  slug: screenpipe-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-experimental-api-openapi.yml
- filename: screenpipe-frames-api-openapi.yml
  format: yaml
  label: Screenpipe Frames API
  slug: screenpipe-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-frames-api-openapi.yml
- filename: screenpipe-meetings-api-openapi.yml
  format: yaml
  label: Screenpipe Meetings API
  slug: screenpipe-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-meetings-api-openapi.yml
- filename: screenpipe-memories-api-openapi.yml
  format: yaml
  label: Screenpipe Memories API
  slug: screenpipe-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-memories-api-openapi.yml
- filename: screenpipe-search-api-openapi.yml
  format: yaml
  label: Screenpipe Search API
  slug: screenpipe-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-search-api-openapi.yml
- filename: screenpipe-speakers-api-openapi.yml
  format: yaml
  label: Screenpipe Speakers API
  slug: screenpipe-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-speakers-api-openapi.yml
- filename: screenpipe-system-api-openapi.yml
  format: yaml
  label: Screenpipe System API
  slug: screenpipe-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-system-api-openapi.yml
- filename: screenpipe-tags-api-openapi.yml
  format: yaml
  label: Screenpipe Tags API
  slug: screenpipe-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-tags-api-openapi.yml
- filename: screenpipe-vault-api-openapi.yml
  format: yaml
  label: Screenpipe Vault API
  slug: screenpipe-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-vault-api-openapi.yml
- filename: screenpipe-vision-api-openapi.yml
  format: yaml
  label: Screenpipe Vision API
  slug: screenpipe-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-vision-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any data mining, robots or similar data gathering or extraction methods designed to scrape or extract data from our Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: If you enable cloud AI, connect an AI Provider, use your own AI Provider account or key, or otherwise configure the Services to send Customer Content, Output, or related information to an AI Provider, you authorize us to process and transmit Customer Content, Output, and related information as needed to provide the applicable AI Feature.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://screenpipe.com/llms.txt
    x-probed: https://screenpi.pe
  train_ai:
    stance: conditional
    text: We do not use Customer Content, Output, or personal information to train artificial intelligence or machine learning models unless you separately and expressly agree in writing.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Screenpipe
provenance_date: '2026-11-10'
provider_name: Screenpipe
provider_slug: screenpipe
slug: screenpipe-ai-preferences
source_date: '2026-11-10'
source_filename: screenpipe-ai-preferences.yml
source_heading: AI Preferences
source_page: https://screenpipe.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Screenpipe\naid: screenpipe\nurl: https://screenpipe.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: We do not use Customer Content, Output, or personal information to train artificial intelligence or machine\n    learning models unless you separately and expressly agree in writing.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If you enable cloud AI, connect an AI Provider, use your own AI Provider account or key, or otherwise configure\n    the Services to send Customer Content, Output, or related information to\
  \ an AI Provider, you authorize us to\n    process and transmit Customer Content, Output, and related information as needed to provide the applicable AI\n    Feature.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any data mining, robots or similar data gathering or extraction methods designed to scrape or extract\n    data from our Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://screenpipe.com/llms.txt\n  x-probed: https://screenpi.pe\n"
source_yaml_url: https://artifacts.apis.io/screenpipe/ai-preferences/screenpipe-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Screenpipe's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Screen Recording
- Screen Memory
- Audio Transcription
- Meeting Intelligence
- Local-First
- Privacy
- AI Agents
- MCP
- Developer Tools
- Productivity
---
