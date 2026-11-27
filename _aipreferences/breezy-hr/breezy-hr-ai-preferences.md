---
api_specs:
- filename: breezy-hr-openapi-generated.yml
  format: yaml
  label: Breezy HR API
  slug: breezy-hr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breezy-hr/openapi/_ae-authored/breezy-hr-openapi-generated.yml
- filename: breezy-hr-breezy-hr-api-api-openapi.yml
  format: yaml
  label: Breezy HR Breezy HR API
  slug: breezy-hr-breezy-hr-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breezy-hr/openapi/breezy-hr-breezy-hr-api-api-openapi.yml
- filename: breezy-hr-sign-in-api-openapi.yml
  format: yaml
  label: Breezy HR Sign In API
  slug: breezy-hr-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breezy-hr/openapi/breezy-hr-sign-in-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or search the Service by any means other than our publicly supported interfaces (for example, “scraping”)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Breezy has optional AI features which may be used at the customer’s discretion.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://breezy.hr/llms.txt
    x-probed: https://breezy.hr
  train_ai:
    stance: prohibited
    text: We do not use your content to train AI models.
  train_genai:
    stance: prohibited
    text: We do not use your content to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Breezy HR
provenance_date: '2026-11-09'
provider_name: Breezy HR
provider_slug: breezy-hr
slug: breezy-hr-ai-preferences
source_date: '2026-11-09'
source_filename: breezy-hr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://breezy.hr/policies/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Breezy HR\naid: breezy-hr\nurl: https://breezy.hr/policies/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your content to train AI models.\nai_use:\n  stance: conditional\n  text: Breezy has optional AI features which may be used at the customer’s discretion.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or search the Service by any means other than our publicly supported interfaces (for example, “scraping”)\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://breezy.hr/llms.txt\n  x-probed: https://breezy.hr\n"
source_yaml_url: https://artifacts.apis.io/breezy-hr/ai-preferences/breezy-hr-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Breezy HR's own page on 2026-11-09.
synthetic: false
tags:
- Hiring
- Applicant Tracking
- Recruiting
- Software-as-a-Service
- Human Resources
---
