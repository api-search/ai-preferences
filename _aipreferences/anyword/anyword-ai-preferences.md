---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: not use or attempt to use any robot, spider, or other device to retrieve, index, scrape, data mine, or in any way gather information, or other materials from the Services;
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
    x-probed: https://www.anyword.com
  train_ai:
    stance: conditional
    text: may utilize the Generated Content on an aggregate and anonymized basis, to improve the Anyword Platform.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Anyword
provenance_date: '2026-11-09'
provider_name: Anyword
provider_slug: anyword
slug: anyword-ai-preferences
source_date: '2026-11-09'
source_filename: anyword-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.anyword.com/anyword-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anyword\naid: anyword\nurl: https://www.anyword.com/anyword-terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: may utilize the Generated Content on an aggregate and anonymized basis, to improve the Anyword Platform.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: not use or attempt to use any robot, spider, or other device to retrieve, index, scrape, data mine, or in\n    any way gather information, or other materials from the Services;\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.anyword.com\n"
source_yaml_url: https://artifacts.apis.io/anyword/ai-preferences/anyword-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Anyword's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Content Generation
- Marketing
- Software-as-a-Service
---
