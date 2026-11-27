---
api_specs:
- filename: overview
  format: yaml
  label: Rightsline Rights API
  slug: rights-api
  spec_type: Postman
  url: https://www.postman.com/kinlaneapi/rightsline/overview
- filename: postman.yaml
  format: yaml
  label: Rightsline Royalties API
  slug: royalties-api
  spec_type: Postman
  url: https://postman.rightsline.com/
- filename: rightsline-availability-api-openapi.yml
  format: yaml
  label: Rightsline Availability API
  slug: rightsline-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-availability-api-openapi.yml
- filename: rightsline-catalog-api-openapi.yml
  format: yaml
  label: Rightsline Catalog API
  slug: rightsline-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-catalog-api-openapi.yml
- filename: rightsline-contacts-api-openapi.yml
  format: yaml
  label: Rightsline Contacts API
  slug: rightsline-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-contacts-api-openapi.yml
- filename: rightsline-lists-api-openapi.yml
  format: yaml
  label: Rightsline Lists API
  slug: rightsline-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-lists-api-openapi.yml
- filename: rightsline-rights-api-openapi.yml
  format: yaml
  label: Rightsline Rights API
  slug: rightsline-rights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-rights-api-openapi.yml
- filename: rightsline-royalties-api-openapi.yml
  format: yaml
  label: Rightsline Royalties API
  slug: rightsline-royalties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-royalties-api-openapi.yml
- filename: rightsline-templates-api-openapi.yml
  format: yaml
  label: Rightsline Templates API
  slug: rightsline-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-templates-api-openapi.yml
- filename: rightsline-workflows-api-openapi.yml
  format: yaml
  label: Rightsline Workflows API
  slug: rightsline-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightsline/openapi/rightsline-workflows-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: AI Features may also recommend or, where configured and authorized by Customer, initiate semi-autonomous or autonomous actions
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: When Customer uses the AI Features, Rightsline may submit Customer Data to Model Providers, subject to the security, privacy and confidentiality commitments Rightsline makes to Customer under the Agreement.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.rightsline.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: Rightsline will not use Customer Data to train or fine-tune any foundation model, large language model or other generative artificial intelligence model, or permit it to be used for such purposes by third parties (including Model Providers, as defined below), except with Customer’s express prior permission.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rightsline
provenance_date: '2026-11-10'
provider_name: Rightsline
provider_slug: rightsline
slug: rightsline-ai-preferences
source_date: '2026-11-10'
source_filename: rightsline-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rightsline.com/ai-addendum/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rightsline\naid: rightsline\nurl: https://www.rightsline.com/ai-addendum/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: Rightsline will not use Customer Data to train or fine-tune any foundation model, large language model or\n    other generative artificial intelligence model, or permit it to be used for such purposes by third parties (including\n    Model Providers, as defined below), except with Customer’s express prior permission.\nai_use:\n  stance: allowed\n  text: When Customer uses the AI Features, Rightsline may submit Customer\
  \ Data to Model Providers, subject to the\n    security, privacy and confidentiality commitments Rightsline makes to Customer under the Agreement.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: AI Features may also recommend or, where configured and authorized by Customer, initiate semi-autonomous\n    or autonomous actions\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rightsline.com\n"
source_yaml_url: https://artifacts.apis.io/rightsline/ai-preferences/rightsline-ai-preferences.yml
stated_fields:
- train_genai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Rightsline's own page on 2026-11-10.
synthetic: false
tags:
- Content Management
- Entertainment
- Media
- Rights Management
- Royalties
---
