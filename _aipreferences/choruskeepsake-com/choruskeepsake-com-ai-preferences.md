---
api_specs:
- filename: choruskeepsake-com-openapi.yml
  format: yaml
  label: Chorus API
  slug: chorus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choruskeepsake-com/openapi/choruskeepsake-com-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: It can do what the connect page lists, such as sending the invitations, reminding people and reading you the messages.
  agent_onboarding:
    stance: allowed
    text: by asking an assistant such as ChatGPT or Claude to set it up for you, and you don't need to sign in to start it or to gather messages.
  agent_purchases:
    stance: prohibited
    text: An assistant never pays for anything.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://choruskeepsake.com/llms.txt
    x-probed: https://choruskeepsake.com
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
name: Chorus Keepsake
provenance_date: '2026-11-09'
provider_name: Chorus Keepsake
provider_slug: choruskeepsake-com
slug: choruskeepsake-com-ai-preferences
source_date: '2026-11-09'
source_filename: choruskeepsake-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://choruskeepsake.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chorus Keepsake\naid: choruskeepsake-com\nurl: https://choruskeepsake.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: by asking an assistant such as ChatGPT or Claude to set it up for you, and you don't need to sign in to\n    start it or to gather messages.\nagent_actions:\n  stance: allowed\n  text: It can do what the connect page lists, such as sending the invitations, reminding people and reading you\n    the messages.\nagent_purchases:\n\
  \  stance: prohibited\n  text: An assistant never pays for anything.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://choruskeepsake.com/llms.txt\n  x-probed: https://choruskeepsake.com\n"
source_yaml_url: https://artifacts.apis.io/choruskeepsake-com/ai-preferences/choruskeepsake-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Chorus Keepsake's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Memories
- Gifts
- Photo Book
- Voice
- Video
---
