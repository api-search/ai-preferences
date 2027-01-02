---
api_specs:
- filename: fandom-openapi-generated.yml
  format: yaml
  label: Fandom API
  slug: fandom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fandom/openapi/_ae-authored/fandom-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: not use any robot, spider, scraper or other automated means to access the Services for any purpose without our express written permission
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.fandom.com
  train_ai:
    stance: conditional
    text: Without our express, prior written consent, use or copy the content for the development of any software program, including, but not limited to, training a machine learning or artificial intelligence (AI) system
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fandom
provenance_date: '2026-11-09'
provider_name: Fandom
provider_slug: fandom
slug: fandom-ai-preferences
source_date: '2026-11-09'
source_filename: fandom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fandom.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fandom\naid: fandom\nurl: https://www.fandom.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Without our express, prior written consent, use or copy the content for the development of any software\n    program, including, but not limited to, training a machine learning or artificial intelligence (AI) system\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: not use any robot, spider, scraper or other automated means to access the\
  \ Services for any purpose without\n    our express written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.fandom.com\n"
source_yaml_url: https://artifacts.apis.io/fandom/ai-preferences/fandom-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Fandom's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Wiki
- Media Wiki
- Media
- Entertainment
- Community
- Content
- Fan Community
---
