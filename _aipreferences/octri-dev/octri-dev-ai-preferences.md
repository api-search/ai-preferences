---
api_specs:
- filename: octri-dev-openapi-generated.yml
  format: yaml
  label: Octri API
  slug: octri-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/_ae-authored/octri-dev-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: reverse engineer the platform, scrape it at scale, or use it to build a competing documentation or SDK-generation product
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: To generate output we send the relevant parts of your spec and documentation to the model providers listed on our subprocessors page
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://octri.dev/llms.txt
    x-probed: https://octri.dev
  train_ai:
    stance: prohibited
    text: We do not use your content to train our own models, and we do not permit our providers to train on it
  train_genai:
    stance: prohibited
    text: We do not use your content to train our own models, and we do not permit our providers to train on it
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Octri
provenance_date: '2026-11-10'
provider_name: Octri
provider_slug: octri-dev
slug: octri-dev-ai-preferences
source_date: '2026-11-10'
source_filename: octri-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://octri.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Octri\naid: octri-dev\nurl: https://octri.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train our own models, and we do not permit our providers to train on it\ntrain_genai:\n  stance: prohibited\n  text: We do not use your content to train our own models, and we do not permit our providers to train on it\nai_use:\n  stance: allowed\n  text: To generate output we send the relevant parts of your spec and documentation to the model providers listed\n    on our subprocessors page\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: reverse engineer the platform, scrape it at scale, or use it to build a competing documentation or SDK-generation\n    product\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://octri.dev/llms.txt\n  x-probed: https://octri.dev\n"
source_yaml_url: https://artifacts.apis.io/octri-dev/ai-preferences/octri-dev-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Octri's own page on 2026-11-10.
synthetic: false
tags:
- Company
- OpenAPI
- Documentation
- SDK
- Monitoring
- MCP
- API Tooling
- API Documentation
- SDK Generation
- API Monitoring
- SDK Monitoring
---
