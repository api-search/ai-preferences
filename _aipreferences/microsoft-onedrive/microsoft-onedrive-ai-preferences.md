---
api_specs:
- filename: microsoft-onedrive-drives-drive-actions-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.drive.Actions API
  slug: microsoft-onedrive-drives-drive-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-drive-actions-api-openapi.yml
- filename: microsoft-onedrive-drives-drive-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.drive API
  slug: microsoft-onedrive-drives-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-drive-api-openapi.yml
- filename: microsoft-onedrive-drives-drive-functions-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.drive.Functions API
  slug: microsoft-onedrive-drives-drive-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-drive-functions-api-openapi.yml
- filename: microsoft-onedrive-drives-driveitem-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.drive Item API
  slug: microsoft-onedrive-drives-driveitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-driveitem-api-openapi.yml
- filename: microsoft-onedrive-drives-list-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.list API
  slug: microsoft-onedrive-drives-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-list-api-openapi.yml
- filename: microsoft-onedrive-drives-user-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Drives.user API
  slug: microsoft-onedrive-drives-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-drives-user-api-openapi.yml
- filename: microsoft-onedrive-groups-drive-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Groups.drive API
  slug: microsoft-onedrive-groups-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-groups-drive-api-openapi.yml
- filename: microsoft-onedrive-groups-site-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Groups.site API
  slug: microsoft-onedrive-groups-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-groups-site-api-openapi.yml
- filename: microsoft-onedrive-me-drive-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Me.drive API
  slug: microsoft-onedrive-me-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-me-drive-api-openapi.yml
- filename: microsoft-onedrive-sites-drive-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Sites.drive API
  slug: microsoft-onedrive-sites-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-sites-drive-api-openapi.yml
- filename: microsoft-onedrive-users-drive-api-openapi.yml
  format: yaml
  label: Microsoft OneDrive Users.drive API
  slug: microsoft-onedrive-users-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-onedrive/openapi/microsoft-onedrive-users-drive-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI services.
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
    llms_txt_url: null
    x-probed: https://www.microsoft.com
  train_ai:
    stance: prohibited
    text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or indirectly) any other AI service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Microsoft OneDrive
provenance_date: '2026-11-10'
provider_name: Microsoft OneDrive
provider_slug: microsoft-onedrive
slug: microsoft-onedrive-ai-preferences
source_date: '2026-11-10'
source_filename: microsoft-onedrive-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Microsoft OneDrive\naid: microsoft-onedrive\nurl: https://www.microsoft.com/en-us/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI\n \
  \   services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/microsoft-onedrive/ai-preferences/microsoft-onedrive-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Microsoft OneDrive's own page on 2026-11-10.
synthetic: false
tags:
- Cloud Storage
- File Storage
- File
- Microsoft
- Microsoft 365
---
