---
api_specs:
- filename: kognitos-analytics-api-openapi.yml
  format: yaml
  label: Kognitos Analytics API
  slug: kognitos-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitos/openapi/kognitos-analytics-api-openapi.yml
- filename: kognitos-automations-api-openapi.yml
  format: yaml
  label: Kognitos Automations API
  slug: kognitos-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitos/openapi/kognitos-automations-api-openapi.yml
- filename: kognitos-books-api-openapi.yml
  format: yaml
  label: Kognitos Books API
  slug: kognitos-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitos/openapi/kognitos-books-api-openapi.yml
- filename: kognitos-exceptions-api-openapi.yml
  format: yaml
  label: Kognitos Exceptions API
  slug: kognitos-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitos/openapi/kognitos-exceptions-api-openapi.yml
- filename: kognitos-files-api-openapi.yml
  format: yaml
  label: Kognitos Files API
  slug: kognitos-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitos/openapi/kognitos-files-api-openapi.yml
- filename: kognitos-organizations-api-openapi.yml
  format: yaml
  label: Kognitos Organizations API
  slug: kognitos-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitos/openapi/kognitos-organizations-api-openapi.yml
- filename: kognitos-runs-api-openapi.yml
  format: yaml
  label: Kognitos Runs API
  slug: kognitos-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitos/openapi/kognitos-runs-api-openapi.yml
- filename: kognitos-workspaces-api-openapi.yml
  format: yaml
  label: Kognitos Workspaces API
  slug: kognitos-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kognitos/openapi/kognitos-workspaces-api-openapi.yml
claim_count: 2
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
    stance: conditional
    text: Customer consents to and authorizes the transfer of Customer Data from the Service to the Third Party Service.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.kognitos.com/llms.txt
    x-probed: https://www.kognitos.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: does not use Customer Data to train foundation models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kognitos
provenance_date: '2026-11-09'
provider_name: Kognitos
provider_slug: kognitos
slug: kognitos-ai-preferences
source_date: '2026-11-09'
source_filename: kognitos-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kognitos.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kognitos\naid: kognitos\nurl: https://www.kognitos.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: does not use Customer Data to train foundation models.\nai_use:\n  stance: conditional\n  text: Customer consents to and authorizes the transfer of Customer Data from the Service to the Third Party Service.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.kognitos.com/llms.txt\n  x-probed: https://www.kognitos.com\n"
source_yaml_url: https://artifacts.apis.io/kognitos/ai-preferences/kognitos-ai-preferences.yml
stated_fields:
- train_genai
- ai_use
summary_line: 2 quoted statements, read from Kognitos's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Agents
- Automation
- Workflow Automation
- Finance Automation
- Accounts Payable
- Neuro-Symbolic AI
- Enterprise
---
