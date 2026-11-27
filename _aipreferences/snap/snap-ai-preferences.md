---
api_specs:
- filename: snap-conversion-api-openapi.yml
  format: yaml
  label: Snap Conversion API
  slug: snap-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snap/openapi/snap-conversion-api-openapi.yml
- filename: snap-events-api-openapi.yml
  format: yaml
  label: Snap Events API
  slug: snap-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snap/openapi/snap-events-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawler, scraper, script, software, or other automated or semi-automated means, processes or interfaces to access, scrape, extract or copy the Services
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
    x-probed: https://www.snap.com
  train_ai:
    stance: prohibited
    text: use or share Outputs that will be used to train, develop, or fine tune models, services, or other AI technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Snap
provenance_date: '2026-11-10'
provider_name: Snap
provider_slug: snap
slug: snap-ai-preferences
source_date: '2026-11-10'
source_filename: snap-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.snap.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Snap\naid: snap\nurl: https://www.snap.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use or share Outputs that will be used to train, develop, or fine tune models, services, or other AI technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, crawler, scraper, script, software, or other automated or semi-automated means, processes\n    or interfaces to access, scrape, extract or copy the\
  \ Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.snap.com\n"
source_yaml_url: https://artifacts.apis.io/snap/ai-preferences/snap-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Snap's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Advertising
- Marketing
- Social Media
- Augmented Reality
- Camera
- Authentication
- Identity
- Conversion
- Attribution
- SDK
---
