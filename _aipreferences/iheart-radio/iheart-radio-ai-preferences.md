---
api_specs:
- filename: openapi.yml
  format: yaml
  label: iHeartRadio Catalog API
  slug: iheartradio-catalog-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/iheart-radio/refs/heads/main/openapi.yml
- filename: openapi.yml
  format: yaml
  label: iHeartRadio Live Stations API
  slug: iheartradio-live-stations-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/iheart-radio/refs/heads/main/openapi.yml
- filename: openapi.yml
  format: yaml
  label: iHeartRadio Podcasts API
  slug: iheartradio-podcasts-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/iheart-radio/refs/heads/main/openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Obtain or attempt to obtain any materials or information through any means not intentionally made available through this iHeart Site, including harvesting or otherwise collecting information about others such as email addresses.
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
    x-probed: https://www.iheart.com
  train_ai:
    stance: prohibited
    text: to create, train (whether directly or indirectly) and/or improve any generative or other artificial intelligence and/or machine learning models
  train_genai:
    stance: prohibited
    text: to create, train (whether directly or indirectly) and/or improve any generative or other artificial intelligence
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: iHeartRadio
provenance_date: '2026-11-09'
provider_name: iHeartRadio
provider_slug: iheart-radio
slug: iheart-radio-ai-preferences
source_date: '2026-11-09'
source_filename: iheart-radio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.iheart.com/content/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: iHeartRadio\naid: iheart-radio\nurl: https://www.iheart.com/content/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: to create, train (whether directly or indirectly) and/or improve any generative or other artificial intelligence\n    and/or machine learning models\ntrain_genai:\n  stance: prohibited\n  text: to create, train (whether directly or indirectly) and/or improve any generative or other artificial intelligence\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Obtain or attempt\
  \ to obtain any materials or information through any means not intentionally made available\n    through this iHeart Site, including harvesting or otherwise collecting information about others such as email\n    addresses.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.iheart.com\n"
source_yaml_url: https://artifacts.apis.io/iheart-radio/ai-preferences/iheart-radio-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from iHeartRadio's own page on 2026-11-09.
synthetic: false
tags:
- Radio
- Podcasts
- Music
- Streaming
- Audio
- Live Radio
- Digital Media
---
