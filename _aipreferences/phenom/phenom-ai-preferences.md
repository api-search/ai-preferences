---
api_specs:
- filename: phenom-applicants-api-openapi.yml
  format: yaml
  label: Phenom Applicants API
  slug: phenom-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-applicants-api-openapi.yml
- filename: phenom-applications-api-openapi.yml
  format: yaml
  label: Phenom Applications API
  slug: phenom-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-applications-api-openapi.yml
- filename: phenom-candidates-api-openapi.yml
  format: yaml
  label: Phenom Candidates API
  slug: phenom-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-candidates-api-openapi.yml
- filename: phenom-jobs-api-openapi.yml
  format: yaml
  label: Phenom Jobs API
  slug: phenom-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-jobs-api-openapi.yml
- filename: phenom-onboarding-api-openapi.yml
  format: yaml
  label: Phenom Onboarding API
  slug: phenom-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-onboarding-api-openapi.yml
- filename: phenom-parsers-api-openapi.yml
  format: yaml
  label: Phenom Parsers API
  slug: phenom-parsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-parsers-api-openapi.yml
- filename: phenom-prediction-api-openapi.yml
  format: yaml
  label: Phenom Prediction API
  slug: phenom-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-prediction-api-openapi.yml
- filename: phenom-tags-api-openapi.yml
  format: yaml
  label: Phenom Tags API
  slug: phenom-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-tags-api-openapi.yml
- filename: phenom-user-management-api-openapi.yml
  format: yaml
  label: Phenom User Management API
  slug: phenom-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-user-management-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You are not allowed to use any program or algorithm, such as web crawlers or bots, including malicious technology such as viruses, trojans, worms, for any purpose relating to the access of use of the Website or any of its contents.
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
    llms_txt_url: https://www.phenom.com/llms.txt
    x-probed: https://www.phenom.com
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
name: Phenom
provenance_date: '2026-11-10'
provider_name: Phenom
provider_slug: phenom
slug: phenom-ai-preferences
source_date: '2026-11-10'
source_filename: phenom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.phenom.com/terms--conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Phenom\naid: phenom\nurl: https://www.phenom.com/terms--conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You are not allowed to use any program or algorithm, such as web crawlers or bots, including malicious technology\n    such as viruses, trojans, worms, for any purpose relating to the access of use of the Website or any of its\n    contents.\nagent_purchases:\n  stance: unstated\n \
  \ text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.phenom.com/llms.txt\n  x-probed: https://www.phenom.com\n"
source_yaml_url: https://artifacts.apis.io/phenom/ai-preferences/phenom-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Phenom's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Human Resources
- Talent Experience
- Recruiting
- Applicant Tracking
- Candidate Experience
- Onboarding
- SCIM
- Resume Parsing
- Skills
- Artificial Intelligence
---
