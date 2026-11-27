---
api_specs:
- filename: mixerbox-gpt-api-openapi.yml
  format: yaml
  label: MixerBox Gpt API
  slug: mixerbox-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixerbox/openapi/mixerbox-gpt-api-openapi.yml
- filename: mixerbox-gpt-plugins-api-openapi.yml
  format: yaml
  label: MixerBox Gpt Plugins API
  slug: mixerbox-gpt-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixerbox/openapi/mixerbox-gpt-plugins-api-openapi.yml
- filename: mixerbox-services-api-openapi.yml
  format: yaml
  label: MixerBox Services API
  slug: mixerbox-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixerbox/openapi/mixerbox-services-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: No End-User or other third-party may use any automated means or form of scraping or data extraction to access, query or otherwise collect material from the MixerBox™ Offerings except as expressly permitted by MixerBox™.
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
    x-probed: https://www.mixerbox.com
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
model: claude-haiku-5-5
name: MixerBox
provenance_date: '2026-11-10'
provider_name: MixerBox
provider_slug: mixerbox
slug: mixerbox-ai-preferences
source_date: '2026-11-10'
source_filename: mixerbox-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mbplayer.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MixerBox\naid: mixerbox\nurl: https://www.mbplayer.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: No End-User or other third-party may use any automated means or form of scraping or data extraction to access,\n    query or otherwise collect material from the MixerBox™ Offerings except as expressly permitted by MixerBox™.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.mixerbox.com\n"
source_yaml_url: https://artifacts.apis.io/mixerbox/ai-preferences/mixerbox-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from MixerBox's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Artificial Intelligence
- ChatGPT Plugins
- GPT Actions
- Music
- Weather
- Translation
- Productivity
---
