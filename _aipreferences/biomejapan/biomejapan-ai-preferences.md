---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: また、お客様は、投稿情報をクロール等で自動的に収集、解析する行為を行ってはならないものとします。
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
    llms_txt_url: https://biome.co.jp/llms.txt
    x-probed: https://biome.co.jp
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
name: Biomejapan
provenance_date: '2026-11-09'
provider_name: Biomejapan
provider_slug: biomejapan
slug: biomejapan-ai-preferences
source_date: '2026-11-09'
source_filename: biomejapan-ai-preferences.yml
source_heading: AI Preferences
source_page: https://biome.co.jp/appmessage/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Biomejapan\naid: biomejapan\nurl: https://biome.co.jp/appmessage/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: また、お客様は、投稿情報をクロール等で自動的に収集、解析する行為を行ってはならないものとします。\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://biome.co.jp/llms.txt\n  x-probed: https://biome.co.jp\n"
source_yaml_url: https://artifacts.apis.io/biomejapan/ai-preferences/biomejapan-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Biomejapan's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Ecology
- Sustainability
- Japan
---
