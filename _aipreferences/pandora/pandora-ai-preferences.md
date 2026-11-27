---
api_specs:
- filename: openapi.yaml
  format: yaml
  label: Pandora GraphQL API
  slug: pandora-graphql-api
  spec_type: OpenAPI
  url: https://developer.pandora.com/docs/reference/graphql/
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Abuse the Pandora Service or Pandora Materials, including by excessively querying systems or making service calls that are not required for the development and functioning of your Developer Application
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
    x-probed: https://www.pandora.com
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
name: Pandora
provenance_date: '2026-11-10'
provider_name: Pandora
provider_slug: pandora
slug: pandora-ai-preferences
source_date: '2026-11-10'
source_filename: pandora-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developer.pandora.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pandora\naid: pandora\nurl: https://developer.pandora.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Abuse the Pandora Service or Pandora Materials, including by excessively querying systems or making service\n    calls that are not required for the development and functioning of your Developer Application\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.pandora.com\n"
source_yaml_url: https://artifacts.apis.io/pandora/ai-preferences/pandora-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Pandora's own page on 2026-11-10.
synthetic: false
tags:
- Music
- Streaming
- Radio
- Podcasts
- Music Genome Project
- Personalization
- Audio
---
