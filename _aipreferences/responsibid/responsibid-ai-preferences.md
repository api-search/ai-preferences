---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape or extract data at unreasonable volume
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Some Services may use rules, automation, machine learning, or artificial intelligence to generate suggestions, summaries, classifications, drafts, or other output
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://responsibid.com
  train_ai:
    stance: conditional
    text: use the Services to build or train a competing product, except with our written permission
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ResponsiBid
provenance_date: '2026-11-10'
provider_name: ResponsiBid
provider_slug: responsibid
slug: responsibid-ai-preferences
source_date: '2026-11-10'
source_filename: responsibid-ai-preferences.yml
source_heading: AI Preferences
source_page: https://responsibid.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ResponsiBid\naid: responsibid\nurl: https://responsibid.com/terms-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Services to build or train a competing product, except with our written permission\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Some Services may use rules, automation, machine learning, or artificial intelligence to generate suggestions,\n    summaries, classifications, drafts, or other output\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape or extract\
  \ data at unreasonable volume\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://responsibid.com\n"
source_yaml_url: https://artifacts.apis.io/responsibid/ai-preferences/responsibid-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from ResponsiBid's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Pricing
- Sales Software
- Home Services
- Software-as-a-Service
---
