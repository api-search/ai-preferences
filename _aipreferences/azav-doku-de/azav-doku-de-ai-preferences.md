---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Er gibt Zugänge nicht an Unbefugte weiter, greift nicht automatisiert in großem Umfang zu und umgeht keine Sicherheitsmaßnahmen.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: KI-Funktionen (Auslesen von Gutscheinen, Entwurf von Berichtstexten) sind optional.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://azav-doku.de/llms.txt
    x-probed: https://azav-doku.de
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
name: AZAV-Doku
provenance_date: '2026-11-09'
provider_name: AZAV-Doku
provider_slug: azav-doku-de
slug: azav-doku-de-ai-preferences
source_date: '2026-11-09'
source_filename: azav-doku-de-ai-preferences.yml
source_heading: AI Preferences
source_page: https://azav-doku.de/agb
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AZAV-Doku\naid: azav-doku-de\nurl: https://azav-doku.de/agb\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: KI-Funktionen (Auslesen von Gutscheinen, Entwurf von Berichtstexten) sind optional.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Er gibt Zugänge nicht an Unbefugte weiter, greift nicht automatisiert in großem Umfang zu und umgeht keine\n    Sicherheitsmaßnahmen.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://azav-doku.de/llms.txt\n  x-probed: https://azav-doku.de\n"
source_yaml_url: https://artifacts.apis.io/azav-doku-de/ai-preferences/azav-doku-de-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AZAV-Doku's own page on 2026-11-09.
synthetic: false
tags:
- AVGS
- Documentation
- Digital Signature
- Free
- German
- Healthcare
---
