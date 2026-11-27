---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Steps that spend credits run only after you approve them, or within the auto-approve budget you set for that connection
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: An assistant cannot buy credits or change your plan
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://autokliq.com/llms.txt
    x-probed: https://autokliq.com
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
name: autokliq
provenance_date: '2026-11-09'
provider_name: autokliq
provider_slug: autokliq-com
slug: autokliq-com-ai-preferences
source_date: '2026-11-09'
source_filename: autokliq-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://autokliq.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: autokliq\naid: autokliq-com\nurl: https://autokliq.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Steps that spend credits run only after you approve them, or within the auto-approve budget you set for\n    that connection\nagent_purchases:\n  stance: prohibited\n  text: An assistant cannot buy credits or change your plan\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://autokliq.com/llms.txt\n  x-probed: https://autokliq.com\n"
source_yaml_url: https://artifacts.apis.io/autokliq-com/ai-preferences/autokliq-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from autokliq's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- YouTube
---
