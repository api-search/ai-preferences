---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access of the Software in an automated manner is not permitted.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: reproduce or otherwise use the data on the Anaqua Site in any manner in conjunction with any artificial intelligence, machine learnings, algorithms, or models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.anaqua.com
  train_ai:
    stance: prohibited
    text: reproduce or otherwise use the data on the Anaqua Site in any manner in conjunction with any artificial intelligence, machine learnings, algorithms, or models (“AI Mechanisms”) or for the purpose of training such AI Mechanisms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Anaqua
provenance_date: '2026-11-09'
provider_name: Anaqua
provider_slug: anaqua
slug: anaqua-ai-preferences
source_date: '2026-11-09'
source_filename: anaqua-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.anaqua.com/legal-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anaqua\naid: anaqua\nurl: https://www.anaqua.com/legal-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: reproduce or otherwise use the data on the Anaqua Site in any manner in conjunction with any artificial\n    intelligence, machine learnings, algorithms, or models (“AI Mechanisms”) or for the purpose of training such\n    AI Mechanisms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: reproduce or otherwise use the data on the Anaqua Site in any manner in conjunction with any artificial\n    intelligence, machine learnings, algorithms, or\
  \ models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access of the Software in an automated manner is not permitted.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.anaqua.com\n"
source_yaml_url: https://artifacts.apis.io/anaqua/ai-preferences/anaqua-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Anaqua's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud
- Intellectual Property
- IP Management
- Patents
- Trademarks
- Legal Tech
- Software-as-a-Service
- Innovation Management
---
