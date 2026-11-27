---
api_specs:
- filename: acord-claims-api-openapi.yml
  format: yaml
  label: ACORD Claims API
  slug: acord-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acord/openapi/acord-claims-api-openapi.yml
- filename: acord-party-api-openapi.yml
  format: yaml
  label: ACORD Party API
  slug: acord-party-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acord/openapi/acord-party-api-openapi.yml
- filename: acord-policy-api-openapi.yml
  format: yaml
  label: ACORD Policy API
  slug: acord-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acord/openapi/acord-policy-api-openapi.yml
- filename: acord-underwriting-api-openapi.yml
  format: yaml
  label: ACORD Underwriting API
  slug: acord-underwriting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acord/openapi/acord-underwriting-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not use any robot, crawler, scraper, script or other automated means to access or copy the ACORD website or its content, or avoid any technical measure ACORD uses to control access to it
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
    llms_txt_url: null
    x-probed: https://www.acord.org
  train_ai:
    stance: prohibited
    text: No content, text, images, or metadata from the ACORD website may be used to develop, train, fine-tune, test, evaluate or improve artificial intelligence, machine learning, or large language models.
  train_genai:
    stance: prohibited
    text: No content, text, images, or metadata from the ACORD website may be used to develop, train, fine-tune, test, evaluate or improve artificial intelligence, machine learning, or large language models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ACORD
provenance_date: '2026-11-09'
provider_name: ACORD
provider_slug: acord
slug: acord-ai-preferences
source_date: '2026-11-09'
source_filename: acord-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.acord.org/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ACORD\naid: acord\nurl: https://www.acord.org/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: No content, text, images, or metadata from the ACORD website may be used to develop, train, fine-tune, test,\n    evaluate or improve artificial intelligence, machine learning, or large language models.\ntrain_genai:\n  stance: prohibited\n  text: No content, text, images, or metadata from the ACORD website may be used to develop, train, fine-tune, test,\n    evaluate or improve artificial intelligence, machine learning, or large language models.\nai_use:\n  stance: unstated\n  text:\
  \ null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not use any robot, crawler, scraper, script or other automated means to access or copy the ACORD\n    website or its content, or avoid any technical measure ACORD uses to control access to it\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.acord.org\n"
source_yaml_url: https://artifacts.apis.io/acord/ai-preferences/acord-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from ACORD's own page on 2026-11-09.
synthetic: false
tags:
- Claims
- Data Standards
- Insurance
- Policy
- Property and Casualty
- Reinsurance
- Standards
- Underwriting
- XML
---
