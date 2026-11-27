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
    stance: prohibited
    text: While DigiLocker facilitates the secure storage, transmission, and sharing of user documents, it does not engage in processing or analysing the content of these documents.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.digilocker.gov.in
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
name: DigiLocker
provenance_date: '2026-11-09'
provider_name: DigiLocker
provider_slug: digilocker
slug: digilocker-ai-preferences
source_date: '2026-11-09'
source_filename: digilocker-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.digilocker.gov.in/web/about/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DigiLocker\naid: digilocker\nurl: https://www.digilocker.gov.in/web/about/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: While DigiLocker facilitates the secure storage, transmission, and sharing of user documents, it does not\n    engage in processing or analysing the content of these documents.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals:\
  \ null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.digilocker.gov.in\n"
source_yaml_url: https://artifacts.apis.io/digilocker/ai-preferences/digilocker-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from DigiLocker's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
