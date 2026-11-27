---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Direct bots, spiders, crawlers, avatars, intelligent agents or any other automated process at Emirates’ computer systems or otherwise, create unreasonable load upon any of Emirates’ computer hardware, network, storage, input/output or electronic control devices or infrastructure.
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
    x-probed: https://emirates.com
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
name: Emirates
provenance_date: '2026-11-09'
provider_name: Emirates
provider_slug: emirates
slug: emirates-ai-preferences
source_date: '2026-11-09'
source_filename: emirates-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.emirates.com/english/information/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Emirates\naid: emirates\nurl: https://www.emirates.com/english/information/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Direct bots, spiders, crawlers, avatars, intelligent agents or any other automated process at Emirates’\n    computer systems or otherwise, create unreasonable load upon any of Emirates’ computer hardware, network, storage,\n    input/output or electronic\
  \ control devices or infrastructure.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://emirates.com\n"
source_yaml_url: https://artifacts.apis.io/emirates/ai-preferences/emirates-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Emirates's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Airlines
- Travel
- Aviation
- Dubai
---
