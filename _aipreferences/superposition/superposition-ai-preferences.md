---
api_specs:
- filename: superposition-api-openapi-generated.yml
  format: yaml
  label: Superposition API Reference Authenticate and integrate with the Superposition API. API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superposition/openapi/_ae-authored/superposition-api-openapi-generated.yml
- filename: superposition-core-openapi-generated.yml
  format: yaml
  label: Superposition core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superposition/openapi/_ae-authored/superposition-core-openapi-generated.yml
- filename: superposition-guides-openapi-generated.yml
  format: yaml
  label: Superposition Guides Set up your workspace, create a role, and run your first search. API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superposition/openapi/_ae-authored/superposition-guides-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You grant us permission to act on your behalf within these services as required to provide our Service, subject to the permissions you grant.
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
    llms_txt_url: https://www.superposition.ai/llms.txt
    x-probed: https://superposition.ai
  train_ai:
    stance: conditional
    text: You grant us a limited license to use Your Data solely for the purpose of providing and improving the Service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Superposition
provenance_date: '2026-11-10'
provider_name: Superposition
provider_slug: superposition
slug: superposition-ai-preferences
source_date: '2026-11-10'
source_filename: superposition-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.superposition.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Superposition\naid: superposition\nurl: https://www.superposition.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You grant us a limited license to use Your Data solely for the purpose of providing and improving the Service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You grant us permission to act on your behalf within these services as required to provide our Service,\n    subject to the permissions you grant.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.superposition.ai/llms.txt\n  x-probed: https://superposition.ai\n"
source_yaml_url: https://artifacts.apis.io/superposition/ai-preferences/superposition-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Superposition's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Recruiting
- Startups
- Talent
- Hiring
---
