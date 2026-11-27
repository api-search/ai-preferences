---
api_specs:
- filename: vim-access-token-retrieval-api-openapi.yml
  format: yaml
  label: Vim Access Token Retrieval API
  slug: vim-access-token-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-access-token-retrieval-api-openapi.yml
- filename: vim-applications-api-openapi.yml
  format: yaml
  label: Vim Applications API
  slug: vim-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-applications-api-openapi.yml
- filename: vim-appointments-api-openapi.yml
  format: yaml
  label: Vim Appointments API
  slug: vim-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-appointments-api-openapi.yml
- filename: vim-authentication-api-openapi.yml
  format: yaml
  label: Vim Authentication API
  slug: vim-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-authentication-api-openapi.yml
- filename: vim-chart-retrieval-api-openapi.yml
  format: yaml
  label: Vim Chart Retrieval API
  slug: vim-chart-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-chart-retrieval-api-openapi.yml
- filename: vim-get-patient-care-insights-api-openapi.yml
  format: yaml
  label: Vim Get Patient Care Insights API
  slug: vim-get-patient-care-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-get-patient-care-insights-api-openapi.yml
- filename: vim-invitations-api-openapi.yml
  format: yaml
  label: Vim Invitations API
  slug: vim-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-invitations-api-openapi.yml
- filename: vim-patient-care-insights-feedback-api-openapi.yml
  format: yaml
  label: Vim Patient Care Insights Feedback API
  slug: vim-patient-care-insights-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-patient-care-insights-feedback-api-openapi.yml
- filename: vim-patient-identification-api-openapi.yml
  format: yaml
  label: Vim Patient Identification API
  slug: vim-patient-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-patient-identification-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automatic or manual process to harvest information from the Site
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
    llms_txt_url: https://www.getvim.ai/llms.txt
    x-probed: https://getvim.com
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
name: Vim
provenance_date: '2026-11-10'
provider_name: Vim
provider_slug: vim
slug: vim-ai-preferences
source_date: '2026-11-10'
source_filename: vim-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getvim.ai/legal/website-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vim\naid: vim\nurl: https://www.getvim.ai/legal/website-terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automatic or manual process to harvest information from the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.getvim.ai/llms.txt\n  x-probed: https://getvim.com\n"
source_yaml_url: https://artifacts.apis.io/vim/ai-preferences/vim-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Vim's own page on 2026-11-10.
synthetic: false
tags:
- Healthcare
- United States
- Clinical AI
- EHR Integration
- Point of Care
- Interoperability
- Value-Based Care
- Care Gaps
- OAuth
- Authentication
---
