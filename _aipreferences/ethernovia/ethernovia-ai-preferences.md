---
api_specs:
- filename: ethernovia-audit-user-trail-api-openapi.yml
  format: yaml
  label: Ethernovia Audit User Trail API
  slug: ethernovia-audit-user-trail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-audit-user-trail-api-openapi.yml
- filename: ethernovia-ec-document-api-openapi.yml
  format: yaml
  label: Ethernovia Ec Document API
  slug: ethernovia-ec-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-ec-document-api-openapi.yml
- filename: ethernovia-ec-document-type-api-openapi.yml
  format: yaml
  label: Ethernovia Ec Document Type API
  slug: ethernovia-ec-document-type-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-ec-document-type-api-openapi.yml
- filename: ethernovia-ec-excluded-domain-api-openapi.yml
  format: yaml
  label: Ethernovia Ec Excluded Domain API
  slug: ethernovia-ec-excluded-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-ec-excluded-domain-api-openapi.yml
- filename: ethernovia-ec-group-api-openapi.yml
  format: yaml
  label: Ethernovia Ec Group API
  slug: ethernovia-ec-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-ec-group-api-openapi.yml
- filename: ethernovia-ec-product-api-openapi.yml
  format: yaml
  label: Ethernovia Ec Product API
  slug: ethernovia-ec-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-ec-product-api-openapi.yml
- filename: ethernovia-ec-product-category-api-openapi.yml
  format: yaml
  label: Ethernovia Ec Product Category API
  slug: ethernovia-ec-product-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-ec-product-category-api-openapi.yml
- filename: ethernovia-ec-product-family-api-openapi.yml
  format: yaml
  label: Ethernovia Ec Product Family API
  slug: ethernovia-ec-product-family-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-ec-product-family-api-openapi.yml
- filename: ethernovia-ec-send-alert-email-api-openapi.yml
  format: yaml
  label: Ethernovia Ec Send Alert Email API
  slug: ethernovia-ec-send-alert-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-ec-send-alert-email-api-openapi.yml
- filename: ethernovia-ec-software-package-api-openapi.yml
  format: yaml
  label: Ethernovia Ec Software Package API
  slug: ethernovia-ec-software-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-ec-software-package-api-openapi.yml
- filename: ethernovia-ec-status-api-openapi.yml
  format: yaml
  label: Ethernovia Ec Status API
  slug: ethernovia-ec-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-ec-status-api-openapi.yml
- filename: ethernovia-my-download-api-openapi.yml
  format: yaml
  label: Ethernovia My Download API
  slug: ethernovia-my-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-my-download-api-openapi.yml
- filename: ethernovia-upload-file-api-openapi.yml
  format: yaml
  label: Ethernovia Upload - File API
  slug: ethernovia-upload-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-upload-file-api-openapi.yml
- filename: ethernovia-users-permissions-auth-api-openapi.yml
  format: yaml
  label: Ethernovia Users-Permissions - Auth API
  slug: ethernovia-users-permissions-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-users-permissions-auth-api-openapi.yml
- filename: ethernovia-users-permissions-users-roles-api-openapi.yml
  format: yaml
  label: Ethernovia Users-Permissions - Users & Roles API
  slug: ethernovia-users-permissions-users-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethernovia/openapi/ethernovia-users-permissions-users-roles-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search/retrieval application, or other device to retrieve or index any portion of the Services
  agent_onboarding:
    stance: prohibited
    text: create any Account by automated means or under false or fraudulent pretenses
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
    x-probed: https://www.ethernovia.com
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
name: Ethernovia
provenance_date: '2026-11-09'
provider_name: Ethernovia
provider_slug: ethernovia
slug: ethernovia-ai-preferences
source_date: '2026-11-09'
source_filename: ethernovia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ethernovia.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ethernovia\naid: ethernovia\nurl: https://www.ethernovia.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: create any Account by automated means or under false or fraudulent pretenses\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search/retrieval application, or other device to retrieve or index any portion\n    of the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ethernovia.com\n"
source_yaml_url: https://artifacts.apis.io/ethernovia/ai-preferences/ethernovia-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Ethernovia's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Semiconductors
- Automotive
- Ethernet
- Networking
- Hardware
- Robotics
- Artificial Intelligence
- Autonomous Vehicles
- Physical AI
---
