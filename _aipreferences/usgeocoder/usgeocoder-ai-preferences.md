---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search/retrieval application, or other device to retrieve or index any portion of the Services or Content
  agent_onboarding:
    stance: prohibited
    text: create user accounts by automated means or under false or fraudulent pretenses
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
    x-probed: https://usgeocoder.com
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
name: USgeocoder
provenance_date: '2026-11-10'
provider_name: USgeocoder
provider_slug: usgeocoder
slug: usgeocoder-ai-preferences
source_date: '2026-11-10'
source_filename: usgeocoder-ai-preferences.yml
source_heading: AI Preferences
source_page: https://usgeocoder.com/termsof_service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: USgeocoder\naid: usgeocoder\nurl: https://usgeocoder.com/termsof_service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: create user accounts by automated means or under false or fraudulent pretenses\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search/retrieval application, or other device to retrieve or index any portion\n    of the Services or Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://usgeocoder.com\n"
source_yaml_url: https://artifacts.apis.io/usgeocoder/ai-preferences/usgeocoder-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from USgeocoder's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Location
- Tax
- District
---
