---
api_specs:
- filename: everyn-ai-alert-rules-api-openapi.yml
  format: yaml
  label: Everyn Alert Rules API
  slug: everyn-ai-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-alert-rules-api-openapi.yml
- filename: everyn-ai-billing-api-openapi.yml
  format: yaml
  label: Everyn Billing API
  slug: everyn-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-billing-api-openapi.yml
- filename: everyn-ai-callable-jobs-api-openapi.yml
  format: yaml
  label: Everyn Callable Jobs API
  slug: everyn-ai-callable-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-callable-jobs-api-openapi.yml
- filename: everyn-ai-dataset-uploads-api-openapi.yml
  format: yaml
  label: Everyn Dataset Uploads API
  slug: everyn-ai-dataset-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-dataset-uploads-api-openapi.yml
- filename: everyn-ai-datasets-api-openapi.yml
  format: yaml
  label: Everyn Datasets API
  slug: everyn-ai-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-datasets-api-openapi.yml
- filename: everyn-ai-exports-api-openapi.yml
  format: yaml
  label: Everyn Exports API
  slug: everyn-ai-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-exports-api-openapi.yml
- filename: everyn-ai-health-api-openapi.yml
  format: yaml
  label: Everyn Health API
  slug: everyn-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-health-api-openapi.yml
- filename: everyn-ai-job-specs-api-openapi.yml
  format: yaml
  label: Everyn Job Specs API
  slug: everyn-ai-job-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-job-specs-api-openapi.yml
- filename: everyn-ai-models-api-openapi.yml
  format: yaml
  label: Everyn Models API
  slug: everyn-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-models-api-openapi.yml
- filename: everyn-ai-organization-admin-api-openapi.yml
  format: yaml
  label: Everyn Organization Admin API
  slug: everyn-ai-organization-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-organization-admin-api-openapi.yml
- filename: everyn-ai-runs-api-openapi.yml
  format: yaml
  label: Everyn Runs API
  slug: everyn-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-runs-api-openapi.yml
- filename: everyn-ai-usage-api-openapi.yml
  format: yaml
  label: Everyn Usage API
  slug: everyn-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-usage-api-openapi.yml
- filename: everyn-ai-webhooks-api-openapi.yml
  format: yaml
  label: Everyn Webhooks API
  slug: everyn-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyn-ai/openapi/everyn-ai-webhooks-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (f) scrape, resell, sublicense, rent, or provide the Services as a service bureau except as an authorized integration for Customer’s own business
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: To provide requested functionality, Everyn may transmit Customer Content to third-party model, hosting, search, data, or tool providers acting for Everyn.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.everyn.ai/llms.txt
    x-probed: https://everyn.ai
  train_ai:
    stance: prohibited
    text: Everyn will not use Customer Input or Output to develop, train, fine-tune, or improve generalized Everyn or third-party models unless Customer gives a separate, explicit opt-in.
  train_genai:
    stance: prohibited
    text: Everyn will not use Customer Input or Output to develop, train, fine-tune, or improve generalized Everyn or third-party models unless Customer gives a separate, explicit opt-in.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Everyn
provenance_date: '2026-11-09'
provider_name: Everyn
provider_slug: everyn-ai
slug: everyn-ai-ai-preferences
source_date: '2026-11-09'
source_filename: everyn-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.everyn.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Everyn\naid: everyn-ai\nurl: https://www.everyn.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Everyn will not use Customer Input or Output to develop, train, fine-tune, or improve generalized Everyn\n    or third-party models unless Customer gives a separate, explicit opt-in.\ntrain_genai:\n  stance: prohibited\n  text: Everyn will not use Customer Input or Output to develop, train, fine-tune, or improve generalized Everyn\n    or third-party models unless Customer gives a separate, explicit opt-in.\nai_use:\n  stance: conditional\n  text: To provide requested functionality,\
  \ Everyn may transmit Customer Content to third-party model, hosting,\n    search, data, or tool providers acting for Everyn.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (f) scrape, resell, sublicense, rent, or provide the Services as a service bureau except as an authorized\n    integration for Customer’s own business\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.everyn.ai/llms.txt\n  x-probed: https://everyn.ai\n"
source_yaml_url: https://artifacts.apis.io/everyn-ai/ai-preferences/everyn-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Everyn's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Productivity
- Agents
- Platform
---
