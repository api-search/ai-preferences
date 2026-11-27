---
api_specs:
- filename: empowerly-status-api-openapi.yml
  format: yaml
  label: Empowerly Status API
  slug: empowerly-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empowerly/openapi/empowerly-status-api-openapi.yml
- filename: empowerly-components-api-openapi.yml
  format: yaml
  label: Empowerly Components API
  slug: empowerly-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empowerly/openapi/empowerly-components-api-openapi.yml
- filename: empowerly-incidents-api-openapi.yml
  format: yaml
  label: Empowerly Incidents API
  slug: empowerly-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empowerly/openapi/empowerly-incidents-api-openapi.yml
- filename: empowerly-maintenance-api-openapi.yml
  format: yaml
  label: Empowerly Maintenance API
  slug: empowerly-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empowerly/openapi/empowerly-maintenance-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Make any automated use of the website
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
    llms_txt_url: https://empowerly.com/llms.txt
    x-probed: https://empowerly.com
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
name: Empowerly
provenance_date: '2026-11-09'
provider_name: Empowerly
provider_slug: empowerly
slug: empowerly-ai-preferences
source_date: '2026-11-09'
source_filename: empowerly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://empowerly.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Empowerly\naid: empowerly\nurl: https://empowerly.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Make any automated use of the website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://empowerly.com/llms.txt\n  x-probed: https://empowerly.com\n"
source_yaml_url: https://artifacts.apis.io/empowerly/ai-preferences/empowerly-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Empowerly's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Education
- EdTech
- College Admissions
- Counseling
- Students
- Career Services
- Consumer Services
- Status Pages
---
