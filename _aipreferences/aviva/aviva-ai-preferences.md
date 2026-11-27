---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: No está permitida ninguna acción o uso de dispositivo, software, u otro medio tendiente a interferir tanto en las actividades y operatoria de Aviva como en la base de datos.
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
    llms_txt_url: https://www.avivacredito.com/llms.txt
    x-probed: https://avivacredito.com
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
name: Aviva
provenance_date: '2026-11-09'
provider_name: Aviva
provider_slug: aviva
slug: aviva-ai-preferences
source_date: '2026-11-09'
source_filename: aviva-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.avivacredito.com/terminos-y-condiciones/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aviva\naid: aviva\nurl: https://www.avivacredito.com/terminos-y-condiciones/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: No está permitida ninguna acción o uso de dispositivo, software, u otro medio tendiente a interferir tanto\n    en las actividades y operatoria de Aviva como en la base de datos.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.avivacredito.com/llms.txt\n  x-probed: https://avivacredito.com\n"
source_yaml_url: https://artifacts.apis.io/aviva/ai-preferences/aviva-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Aviva's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Services
- Fintech
- Lending
- Consumer Credit
- Loans
- SOFOM
- Mexico
---
