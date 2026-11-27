---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    x-probed: https://www.breezy.com
  train_ai:
    stance: prohibited
    text: Use the Service or Content to train, manipulate, service or otherwise engage with machine learning or any other artificial intelligence algorithm.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Breezy
provenance_date: '2026-11-09'
provider_name: Breezy
provider_slug: breezy
slug: breezy-ai-preferences
source_date: '2026-11-09'
source_filename: breezy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.breezy.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Breezy\naid: breezy\nurl: https://app.breezy.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Use the Service or Content to train, manipulate, service or otherwise engage with machine learning or any\n    other artificial intelligence algorithm.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.breezy.com\n"
source_yaml_url: https://artifacts.apis.io/breezy/ai-preferences/breezy-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Breezy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- PropTech
- Real Estate
- Real Estate Technology
- Artificial Intelligence
- CRM
- Mobile
---
