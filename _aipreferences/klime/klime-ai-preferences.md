---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Klime proposes a plan for each request and runs it once a person on your team approves it.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You grant us the rights we need to host, process, and display Your Content so we can run the Services for you, including sending it to the AI providers that power Klime.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://klime.com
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
name: Klime
provenance_date: '2026-11-09'
provider_name: Klime
provider_slug: klime
slug: klime-ai-preferences
source_date: '2026-11-09'
source_filename: klime-ai-preferences.yml
source_heading: AI Preferences
source_page: https://klime.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 'Klime '\naid: klime\nurl: https://klime.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You grant us the rights we need to host, process, and display Your Content so we can run the Services for\n    you, including sending it to the AI providers that power Klime.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Klime proposes a plan for each request and runs it once a person on your team approves it.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://klime.com\n"
source_yaml_url: https://artifacts.apis.io/klime/ai-preferences/klime-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Klime's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Productivity
- Software-as-a-Service
- Collaboration
---
