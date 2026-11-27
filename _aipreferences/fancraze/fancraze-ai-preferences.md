---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: involve using, employing, or operating Bots or other similar forms of automation to engage in any activity or transaction on the Platform (including, without limitation, purchases of Packs, or of collectibles on the Marketplace)
  agent_onboarding:
    stance: prohibited
    text: involve creating user accounts by automated means or under false or fraudulent pretenses
  agent_purchases:
    stance: prohibited
    text: involve using, employing, or operating Bots or other similar forms of automation to engage in any activity or transaction on the Platform (including, without limitation, purchases of Packs, or of collectibles on the Marketplace)
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.fancraze.com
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
name: FanCraze
provenance_date: '2026-11-09'
provider_name: FanCraze
provider_slug: fancraze
slug: fancraze-ai-preferences
source_date: '2026-11-09'
source_filename: fancraze-ai-preferences.yml
source_heading: AI Preferences
source_page: https://matchday.fancraze.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FanCraze\naid: fancraze\nurl: https://matchday.fancraze.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: involve creating user accounts by automated means or under false or fraudulent pretenses\nagent_actions:\n  stance: prohibited\n  text: involve using, employing, or operating Bots or other similar forms of automation to engage in any activity\n    or transaction on the Platform (including, without limitation, purchases of Packs,\
  \ or of collectibles on the\n    Marketplace)\nagent_purchases:\n  stance: prohibited\n  text: involve using, employing, or operating Bots or other similar forms of automation to engage in any activity\n    or transaction on the Platform (including, without limitation, purchases of Packs, or of collectibles on the\n    Marketplace)\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.fancraze.com\n"
source_yaml_url: https://artifacts.apis.io/fancraze/ai-preferences/fancraze-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from FanCraze's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Cricket
- Sports
- Collectibles
- Fantasy Sports
- Gaming
- Digital Collectibles
- Trading
---
