---
api_specs:
- filename: worklittle-job-boards-api-openapi.yml
  format: yaml
  label: Worklittle Job Boards API
  slug: worklittle-job-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-job-boards-api-openapi.yml
- filename: worklittle-jobs-api-openapi.yml
  format: yaml
  label: Worklittle Jobs API
  slug: worklittle-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-jobs-api-openapi.yml
- filename: worklittle-agent-documents-api-openapi.yml
  format: yaml
  label: Worklittle Agent Documents API
  slug: worklittle-agent-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-agent-documents-api-openapi.yml
- filename: worklittle-apply-api-openapi.yml
  format: yaml
  label: Worklittle Apply API
  slug: worklittle-apply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-apply-api-openapi.yml
- filename: worklittle-attendance-api-openapi.yml
  format: yaml
  label: Worklittle Attendance API
  slug: worklittle-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-attendance-api-openapi.yml
- filename: worklittle-billing-api-openapi.yml
  format: yaml
  label: Worklittle Billing API
  slug: worklittle-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-billing-api-openapi.yml
- filename: worklittle-candidates-api-openapi.yml
  format: yaml
  label: Worklittle Candidates API
  slug: worklittle-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-candidates-api-openapi.yml
- filename: worklittle-documents-api-openapi.yml
  format: yaml
  label: Worklittle Documents API
  slug: worklittle-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-documents-api-openapi.yml
- filename: worklittle-email-offers-api-openapi.yml
  format: yaml
  label: Worklittle Email Offers API
  slug: worklittle-email-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-email-offers-api-openapi.yml
- filename: worklittle-employees-api-openapi.yml
  format: yaml
  label: Worklittle Employees API
  slug: worklittle-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-employees-api-openapi.yml
- filename: worklittle-employer-jobs-api-openapi.yml
  format: yaml
  label: Worklittle Employer Jobs API
  slug: worklittle-employer-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-employer-jobs-api-openapi.yml
- filename: worklittle-job-listings-api-openapi.yml
  format: yaml
  label: Worklittle Job Listings API
  slug: worklittle-job-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-job-listings-api-openapi.yml
- filename: worklittle-organization-api-openapi.yml
  format: yaml
  label: Worklittle Organization API
  slug: worklittle-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-organization-api-openapi.yml
- filename: worklittle-surveys-api-openapi.yml
  format: yaml
  label: Worklittle Surveys API
  slug: worklittle-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-surveys-api-openapi.yml
- filename: worklittle-webhooks-api-openapi.yml
  format: yaml
  label: Worklittle Webhooks API
  slug: worklittle-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-webhooks-api-openapi.yml
- filename: worklittle-people-api-openapi.yml
  format: yaml
  label: Worklittle People API
  slug: worklittle-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-people-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, harvest, or copy non-public data except through interfaces we expressly make available for that purpose and in accordance with any applicable documentation and rate limits.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some features use AI to generate suggestions, drafts, summaries, images, or automated actions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://worklittle.com/llms.txt
    x-probed: https://worklittle.com
  train_ai:
    stance: prohibited
    text: Use output from the Services to train a competing model or to build a competing product, except as permitted by an applicable open-source license.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Worklittle
provenance_date: '2026-11-10'
provider_name: Worklittle
provider_slug: worklittle
slug: worklittle-ai-preferences
source_date: '2026-11-10'
source_filename: worklittle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://worklittle.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Worklittle\naid: worklittle\nurl: https://worklittle.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use output from the Services to train a competing model or to build a competing product, except as permitted\n    by an applicable open-source license.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Some features use AI to generate suggestions, drafts, summaries, images, or automated actions.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, harvest, or copy non-public data\
  \ except through interfaces we expressly make available for that\n    purpose and in accordance with any applicable documentation and rate limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://worklittle.com/llms.txt\n  x-probed: https://worklittle.com\n"
source_yaml_url: https://artifacts.apis.io/worklittle/ai-preferences/worklittle-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Worklittle's own page on 2026-11-10.
synthetic: false
tags:
- Job Search
- Applicant Tracking
- Recruiting
- Workforce Intelligence
- Job Board
- Webhook
- MCP
---
