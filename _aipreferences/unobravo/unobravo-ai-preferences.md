---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Utilizzare qualunque robot, spider, applicazione di ricerca/reperimento di siti, o qualunque altro dispositivo, processo o mezzo automatico per accedere, recuperare, effettuare scraping o indicizzare qualunque porzione della web app o dei suoi contenuti.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: L’Utente riconosce e accetta che la Piattaforma potrà integrare strumenti di intelligenza artificiale
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.unobravo.com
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
name: Unobravo
provenance_date: '2026-11-10'
provider_name: Unobravo
provider_slug: unobravo
slug: unobravo-ai-preferences
source_date: '2026-11-10'
source_filename: unobravo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.unobravo.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Unobravo\naid: unobravo\nurl: https://www.unobravo.com/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: L’Utente riconosce e accetta che la Piattaforma potrà integrare strumenti di intelligenza artificiale\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Utilizzare qualunque robot, spider, applicazione di ricerca/reperimento di siti, o qualunque altro dispositivo,\n    processo o mezzo automatico per accedere, recuperare, effettuare\
  \ scraping o indicizzare qualunque porzione della\n    web app o dei suoi contenuti.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.unobravo.com\n"
source_yaml_url: https://artifacts.apis.io/unobravo/ai-preferences/unobravo-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Unobravo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Mental Health
- Psychology
- Telehealth
- Online Therapy
- Healthcare
---
