---
api_specs:
- filename: laserdata-account-api-openapi.yml
  format: yaml
  label: LaserData Account API
  slug: laserdata-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-account-api-openapi.yml
- filename: laserdata-api-keys-api-openapi.yml
  format: yaml
  label: LaserData API Keys API
  slug: laserdata-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-api-keys-api-openapi.yml
- filename: laserdata-audit-api-openapi.yml
  format: yaml
  label: LaserData Audit API
  slug: laserdata-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-audit-api-openapi.yml
- filename: laserdata-billing-api-openapi.yml
  format: yaml
  label: LaserData Billing API
  slug: laserdata-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-billing-api-openapi.yml
- filename: laserdata-cloud-accounts-api-openapi.yml
  format: yaml
  label: LaserData Cloud Accounts API
  slug: laserdata-cloud-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-cloud-accounts-api-openapi.yml
- filename: laserdata-clouds-api-openapi.yml
  format: yaml
  label: LaserData Clouds API
  slug: laserdata-clouds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-clouds-api-openapi.yml
- filename: laserdata-connectors-api-openapi.yml
  format: yaml
  label: LaserData Connectors API
  slug: laserdata-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-connectors-api-openapi.yml
- filename: laserdata-deployments-api-openapi.yml
  format: yaml
  label: LaserData Deployments API
  slug: laserdata-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-deployments-api-openapi.yml
- filename: laserdata-divisions-api-openapi.yml
  format: yaml
  label: LaserData Divisions API
  slug: laserdata-divisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-divisions-api-openapi.yml
- filename: laserdata-environments-api-openapi.yml
  format: yaml
  label: LaserData Environments API
  slug: laserdata-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-environments-api-openapi.yml
- filename: laserdata-invitations-api-openapi.yml
  format: yaml
  label: LaserData Invitations API
  slug: laserdata-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-invitations-api-openapi.yml
- filename: laserdata-members-api-openapi.yml
  format: yaml
  label: LaserData Members API
  slug: laserdata-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-members-api-openapi.yml
- filename: laserdata-notification-channels-api-openapi.yml
  format: yaml
  label: LaserData Notification Channels API
  slug: laserdata-notification-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-notification-channels-api-openapi.yml
- filename: laserdata-notification-subscriptions-api-openapi.yml
  format: yaml
  label: LaserData Notification Subscriptions API
  slug: laserdata-notification-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-notification-subscriptions-api-openapi.yml
- filename: laserdata-notifications-api-openapi.yml
  format: yaml
  label: LaserData Notifications API
  slug: laserdata-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-notifications-api-openapi.yml
- filename: laserdata-payments-api-openapi.yml
  format: yaml
  label: LaserData Payments API
  slug: laserdata-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-payments-api-openapi.yml
- filename: laserdata-roles-api-openapi.yml
  format: yaml
  label: LaserData Roles API
  slug: laserdata-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-roles-api-openapi.yml
- filename: laserdata-tenants-api-openapi.yml
  format: yaml
  label: LaserData Tenants API
  slug: laserdata-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-tenants-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use the Services for spam, malware, phishing, credential harvesting, botnets, denial-of-service attacks, scraping, unauthorized scanning, crypto mining, or other abusive activity.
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
    content_signals: true
    llms_txt_url: https://laserdata.com/llms.txt
    x-probed: https://laserdata.com
  train_ai:
    stance: prohibited
    text: We do not use Customer Data to train, fine-tune, or improve artificial intelligence or machine learning models for the benefit of LaserData or third parties unless you expressly agree in writing.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LaserData
provenance_date: '2026-11-09'
provider_name: LaserData
provider_slug: laserdata
slug: laserdata-ai-preferences
source_date: '2026-11-09'
source_filename: laserdata-ai-preferences.yml
source_heading: AI Preferences
source_page: https://laserdata.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LaserData\naid: laserdata\nurl: https://laserdata.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Data to train, fine-tune, or improve artificial intelligence or machine learning\n    models for the benefit of LaserData or third parties unless you expressly agree in writing.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use the Services for spam, malware, phishing, credential harvesting, botnets, denial-of-service\n\
  \    attacks, scraping, unauthorized scanning, crypto mining, or other abusive activity.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://laserdata.com/llms.txt\n  x-probed: https://laserdata.com\n"
source_yaml_url: https://artifacts.apis.io/laserdata/ai-preferences/laserdata-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from LaserData's own page on 2026-11-09.
synthetic: false
tags:
- Streaming
- Message Streaming
- Event Streaming
- Data Infrastructure
- Real-Time
- Apache Iggy
- Rust
- Cloud Infrastructure
- AI Agents
- Observability
- Company
---
