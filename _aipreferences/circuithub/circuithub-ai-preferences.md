---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to access (or attempt to access) any of the Services through any automated means such as web scrapers or any other data mining techniques or technology used to monitor and/or copy any of the web pages, data or content found on the CircuitHub site.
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
    x-probed: https://circuithub.com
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
name: CircuitHub
provenance_date: '2026-11-09'
provider_name: CircuitHub
provider_slug: circuithub
slug: circuithub-ai-preferences
source_date: '2026-11-09'
source_filename: circuithub-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.circuithub.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CircuitHub\naid: circuithub\nurl: https://www.circuithub.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to access (or attempt to access) any of the Services through any automated means such as web\n    scrapers or any other data mining techniques or technology used to monitor and/or copy any of the web pages,\n    data or content found on the CircuitHub\
  \ site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://circuithub.com\n"
source_yaml_url: https://artifacts.apis.io/circuithub/ai-preferences/circuithub-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CircuitHub's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Electronics Manufacturing
- PCB Assembly
- Hardware
- Robotics
- Manufacturing
- Prototyping
- Supply Chain
---
