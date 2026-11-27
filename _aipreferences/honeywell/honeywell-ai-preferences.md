---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, or other automatic device, process, or means to access the Site for any purpose, including monitoring or copying any of the material on the Site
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
    x-probed: https://www.honeywell.com
  train_ai:
    stance: prohibited
    text: You are strictly prohibited from using any information, content, or materials on, or otherwise derived from, the Site for purposes of, or related to, training artificial intelligence technologies
  train_genai:
    stance: prohibited
    text: training such technologies to generate text, images, audio, or other content in any style, form, or manner
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Honeywell
provenance_date: '2026-11-09'
provider_name: Honeywell
provider_slug: honeywell
slug: honeywell-ai-preferences
source_date: '2026-11-09'
source_filename: honeywell-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.honeywell.com/us/en/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Honeywell\naid: honeywell\nurl: https://www.honeywell.com/us/en/legal/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You are strictly prohibited from using any information, content, or materials on, or otherwise derived from,\n    the Site for purposes of, or related to, training artificial intelligence technologies\ntrain_genai:\n  stance: prohibited\n  text: training such technologies to generate text, images, audio, or other content in any style, form, or manner\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: use any robot, spider, or other automatic device, process, or means to access the Site for any purpose,\n    including monitoring or copying any of the material on the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.honeywell.com\n"
source_yaml_url: https://artifacts.apis.io/honeywell/ai-preferences/honeywell-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Honeywell's own page on 2026-11-09.
synthetic: false
tags:
- Aerospace
- Building Automation
- Industrial IoT
- Manufacturing
- Fortune 100
- Industrial
- Cybersecurity
---
