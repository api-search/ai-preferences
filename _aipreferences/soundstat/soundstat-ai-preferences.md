---
api_specs:
- filename: soundstat-genres-api-openapi.yml
  format: yaml
  label: SoundStat Genres API
  slug: soundstat-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstat/openapi/soundstat-genres-api-openapi.yml
- filename: soundstat-recommendations-api-openapi.yml
  format: yaml
  label: SoundStat Recommendations API
  slug: soundstat-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstat/openapi/soundstat-recommendations-api-openapi.yml
- filename: soundstat-stats-api-openapi.yml
  format: yaml
  label: SoundStat Stats API
  slug: soundstat-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstat/openapi/soundstat-stats-api-openapi.yml
- filename: soundstat-track-api-openapi.yml
  format: yaml
  label: SoundStat Track API
  slug: soundstat-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstat/openapi/soundstat-track-api-openapi.yml
- filename: soundstat-tracks-api-openapi.yml
  format: yaml
  label: SoundStat Tracks API
  slug: soundstat-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundstat/openapi/soundstat-tracks-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://soundstat.info/llms.txt
    x-probed: https://soundstat.info
  train_ai:
    stance: allowed
    text: including using the Output as features or training data for machine-learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SoundStat
provenance_date: '2026-11-10'
provider_name: SoundStat
provider_slug: soundstat
slug: soundstat-ai-preferences
source_date: '2026-11-10'
source_filename: soundstat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://soundstat.info/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SoundStat\naid: soundstat\nurl: https://soundstat.info/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: including using the Output as features or training data for machine-learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://soundstat.info/llms.txt\n  x-probed: https://soundstat.info\n"
source_yaml_url: https://artifacts.apis.io/soundstat/ai-preferences/soundstat-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from SoundStat's own page on 2026-11-10.
synthetic: false
tags:
- Music
- Audio Analysis
- Audio Features
- Recommendations
- Track Analysis
- Spotify Alternative
---
