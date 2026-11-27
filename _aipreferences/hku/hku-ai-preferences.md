---
api_specs:
- filename: hku-discovery-api-openapi.yml
  format: yaml
  label: University of Hong Kong Discovery API
  slug: hku-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hku/openapi/hku-discovery-api-openapi.yml
- filename: hku-oauth-api-openapi.yml
  format: yaml
  label: University of Hong Kong O Auth API
  slug: hku-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hku/openapi/hku-oauth-api-openapi.yml
claim_count: 1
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
    text: The use of AI tools should be properly cited to state its contributions, alongside a declaration of how human judgment and oversight were exercised to achieve the final product.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.hku.hk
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
model: claude-sonnet-5-5
name: University of Hong Kong
provenance_date: '2026-11-09'
provider_name: University of Hong Kong
provider_slug: hku
slug: hku-ai-preferences
source_date: '2026-11-09'
source_filename: hku-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aied.talic.hku.hk/aipolicy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Hong Kong\naid: hku\nurl: https://aied.talic.hku.hk/aipolicy/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-sonnet-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The use of AI tools should be properly cited to state its contributions, alongside a declaration of how\n    human judgment and oversight were exercised to achieve the final product.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.hku.hk\n"
source_yaml_url: https://artifacts.apis.io/hku/ai-preferences/hku-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from University of Hong Kong's own page on 2026-11-09.
synthetic: false
tags:
- Education
- Higher Education
- University
- Hong Kong
- Identity Federation
- SSO
- Research Data
- Open Access
- Artificial Intelligence
- Research Computing
---
