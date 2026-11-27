---
api_specs:
- filename: actionbox-cloud-account-api-openapi.yml
  format: yaml
  label: actionbox-cloud Account API
  slug: actionbox-cloud-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-account-api-openapi.yml
- filename: actionbox-cloud-actions-api-openapi.yml
  format: yaml
  label: actionbox-cloud Actions API
  slug: actionbox-cloud-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-actions-api-openapi.yml
- filename: actionbox-cloud-analytics-api-openapi.yml
  format: yaml
  label: actionbox-cloud Analytics API
  slug: actionbox-cloud-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-analytics-api-openapi.yml
- filename: actionbox-cloud-auth-api-openapi.yml
  format: yaml
  label: actionbox-cloud Auth API
  slug: actionbox-cloud-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-auth-api-openapi.yml
- filename: actionbox-cloud-billing-api-openapi.yml
  format: yaml
  label: actionbox-cloud Billing API
  slug: actionbox-cloud-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-billing-api-openapi.yml
- filename: actionbox-cloud-dashboard-api-openapi.yml
  format: yaml
  label: actionbox-cloud Dashboard API
  slug: actionbox-cloud-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-dashboard-api-openapi.yml
- filename: actionbox-cloud-devices-api-openapi.yml
  format: yaml
  label: actionbox-cloud Devices API
  slug: actionbox-cloud-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-devices-api-openapi.yml
- filename: actionbox-cloud-documentation-api-openapi.yml
  format: yaml
  label: actionbox-cloud Documentation API
  slug: actionbox-cloud-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-documentation-api-openapi.yml
- filename: actionbox-cloud-feedback-api-openapi.yml
  format: yaml
  label: actionbox-cloud Feedback API
  slug: actionbox-cloud-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-feedback-api-openapi.yml
- filename: actionbox-cloud-notifications-api-openapi.yml
  format: yaml
  label: actionbox-cloud Notifications API
  slug: actionbox-cloud-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-notifications-api-openapi.yml
- filename: actionbox-cloud-runs-api-openapi.yml
  format: yaml
  label: actionbox-cloud Runs API
  slug: actionbox-cloud-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-runs-api-openapi.yml
- filename: actionbox-cloud-slack-api-openapi.yml
  format: yaml
  label: actionbox-cloud Slack API
  slug: actionbox-cloud-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-slack-api-openapi.yml
- filename: actionbox-cloud-sources-api-openapi.yml
  format: yaml
  label: actionbox-cloud Sources API
  slug: actionbox-cloud-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-sources-api-openapi.yml
- filename: actionbox-cloud-system-api-openapi.yml
  format: yaml
  label: actionbox-cloud System API
  slug: actionbox-cloud-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-system-api-openapi.yml
- filename: actionbox-cloud-watches-api-openapi.yml
  format: yaml
  label: actionbox-cloud Watches API
  slug: actionbox-cloud-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-watches-api-openapi.yml
- filename: actionbox-cloud-webhooks-api-openapi.yml
  format: yaml
  label: actionbox-cloud Webhooks API
  slug: actionbox-cloud-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-webhooks-api-openapi.yml
- filename: actionbox-cloud-workspaces-api-openapi.yml
  format: yaml
  label: actionbox-cloud Workspaces API
  slug: actionbox-cloud-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-workspaces-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://actionbox.cloud/llms.txt
    x-probed: https://actionbox.cloud
  train_ai:
    stance: prohibited
    text: Actionbox will never sell your Customer Content or use your Action titles, descriptions, options, metadata, code snippets, form inputs, or decision responses to train artificial intelligence or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: actionbox-cloud
provenance_date: '2026-11-09'
provider_name: actionbox-cloud
provider_slug: actionbox-cloud
slug: actionbox-cloud-ai-preferences
source_date: '2026-11-09'
source_filename: actionbox-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://actionbox.cloud/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: actionbox-cloud\naid: actionbox-cloud\nurl: https://actionbox.cloud/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Actionbox will never sell your Customer Content or use your Action titles, descriptions, options, metadata,\n    code snippets, form inputs, or decision responses to train artificial intelligence or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://actionbox.cloud/llms.txt\n  x-probed: https://actionbox.cloud\n"
source_yaml_url: https://artifacts.apis.io/actionbox-cloud/ai-preferences/actionbox-cloud-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from actionbox-cloud's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Human-in-the-Loop
- Automation
- Approval
- Cloud
---
