---
api_specs:
- filename: fastmetal-ai-api-openapi-generated.yml
  format: yaml
  label: fastmetal-ai api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastmetal-ai/openapi/_ae-authored/fastmetal-ai-api-openapi-generated.yml
- filename: fastmetal-ai-core-openapi-generated.yml
  format: yaml
  label: fastmetal-ai core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastmetal-ai/openapi/_ae-authored/fastmetal-ai-core-openapi-generated.yml
- filename: fastmetal-ai-guides-openapi-generated.yml
  format: yaml
  label: fastmetal-ai All guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastmetal-ai/openapi/_ae-authored/fastmetal-ai-guides-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: collect information from the Service by scraping or other automated means.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Through the Service, the Company provides an environment in which the User can call Models served by Upstream Providers with a single API key and a single endpoint.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://fastmetal.ai/llms.txt
    x-probed: https://fastmetal.ai
  train_ai:
    stance: conditional
    text: they include Upstream Providers that retain Inference Data or use it to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: fastmetal-ai
provenance_date: '2026-11-09'
provider_name: fastmetal-ai
provider_slug: fastmetal-ai
slug: fastmetal-ai-ai-preferences
source_date: '2026-11-09'
source_filename: fastmetal-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fastmetal.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: fastmetal-ai\naid: fastmetal-ai\nurl: https://fastmetal.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: they include Upstream Providers that retain Inference Data or use it to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Through the Service, the Company provides an environment in which the User can call Models served by Upstream\n    Providers with a single API key and a single endpoint.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: collect information from the Service\
  \ by scraping or other automated means.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://fastmetal.ai/llms.txt\n  x-probed: https://fastmetal.ai\n"
source_yaml_url: https://artifacts.apis.io/fastmetal-ai/ai-preferences/fastmetal-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from fastmetal-ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Platform
- Cloud
---
