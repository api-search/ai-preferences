---
api_specs:
- filename: spritefusion-com-openapi-generated.yml
  format: yaml
  label: spritefusion-com API
  slug: spritefusion-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritefusion-com/openapi/_ae-authored/spritefusion-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may automate development-time workflows through Our documented API and official integrations. This permission does not authorize scraping, browser automation outside documented interfaces, bypassing access controls, or using undocumented endpoints.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some features rely on third-party service providers and AI infrastructure providers. You authorize Us to send User Content, generation settings, and job metadata to those providers as needed to provide the requested feature
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.spritefusion.com/llms.txt
    x-probed: https://spritefusion.com
  train_ai:
    stance: prohibited
    text: Use Outputs, Service data, or Service access to train, fine-tune, benchmark, or improve machine-learning models without Our prior written permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: spritefusion-com
provenance_date: '2026-11-10'
provider_name: spritefusion-com
provider_slug: spritefusion-com
slug: spritefusion-com-ai-preferences
source_date: '2026-11-10'
source_filename: spritefusion-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.spritefusion.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: spritefusion-com\naid: spritefusion-com\nurl: https://www.spritefusion.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use Outputs, Service data, or Service access to train, fine-tune, benchmark, or improve machine-learning\n    models without Our prior written permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Some features rely on third-party service providers and AI infrastructure providers. You authorize Us to\n    send User Content, generation settings, and job metadata to those providers as needed to provide the requested\n\
  \    feature\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may automate development-time workflows through Our documented API and official integrations. This permission\n    does not authorize scraping, browser automation outside documented interfaces, bypassing access controls, or\n    using undocumented endpoints.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.spritefusion.com/llms.txt\n  x-probed: https://spritefusion.com\n"
source_yaml_url: https://artifacts.apis.io/spritefusion-com/ai-preferences/spritefusion-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from spritefusion-com's own page on 2026-11-10.
synthetic: false
tags:
- Game Development
- Pixel Art
- Tilemap Editor
- 2D Games
- Open Source
---
