---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'Un assistente collegato non può fare più di quanto potrebbe fare l’Utente per conto del quale opera: agisce entro gli stessi permessi.'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Per estrarre i dati da un documento e per far funzionare gli agenti AI del prodotto, il Servizio invia il contenuto del documento a OpenAI
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://custodo.ai/llms.txt
    x-probed: https://custodo.ai
  train_ai:
    stance: prohibited
    text: Il Fornitore non usa i Dati del Cliente per addestrare modelli di intelligenza artificiale
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Custodo
provenance_date: '2026-11-09'
provider_name: Custodo
provider_slug: custodo-ai
slug: custodo-ai-ai-preferences
source_date: '2026-11-09'
source_filename: custodo-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://custodo.ai/termini
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Custodo\naid: custodo-ai\nurl: https://custodo.ai/termini\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Il Fornitore non usa i Dati del Cliente per addestrare modelli di intelligenza artificiale\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Per estrarre i dati da un documento e per far funzionare gli agenti AI del prodotto, il Servizio invia il\n    contenuto del documento a OpenAI\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'Un assistente collegato non può fare più di quanto potrebbe fare\
  \ l’Utente per conto del quale opera: agisce\n    entro gli stessi permessi.'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://custodo.ai/llms.txt\n  x-probed: https://custodo.ai\n"
source_yaml_url: https://artifacts.apis.io/custodo-ai/ai-preferences/custodo-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Custodo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Document Management
- Business Management
- Small Business
- Digital Preservation
- E-Signature
- CRM
- Expense Management
- Time and Attendance
- AI Assistant
- MCP
- Italy
---
