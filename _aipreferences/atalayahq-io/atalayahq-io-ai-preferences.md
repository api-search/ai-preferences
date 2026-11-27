---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: El asistente actúa con tus permisos y lo que hace queda en el historial a tu nombre.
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
    llms_txt_url: https://atalayahq.io/llms.txt
    x-probed: https://atalayahq.io
  train_ai:
    stance: prohibited
    text: Sólo lo usamos para prestarte el servicio, como encargados del tratamiento según el encargo de tratamiento
  train_genai:
    stance: prohibited
    text: Sólo lo usamos para prestarte el servicio, como encargados del tratamiento según el encargo de tratamiento
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Atalaya
provenance_date: '2026-11-09'
provider_name: Atalaya
provider_slug: atalayahq-io
slug: atalayahq-io-ai-preferences
source_date: '2026-11-09'
source_filename: atalayahq-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://atalayahq.io/condiciones/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atalaya\naid: atalayahq-io\nurl: https://atalayahq.io/condiciones/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Sólo lo usamos para prestarte el servicio, como encargados del tratamiento según el encargo de tratamiento\ntrain_genai:\n  stance: prohibited\n  text: Sólo lo usamos para prestarte el servicio, como encargados del tratamiento según el encargo de tratamiento\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: El asistente actúa con tus permisos y lo que hace queda en el historial a\
  \ tu nombre.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://atalayahq.io/llms.txt\n  x-probed: https://atalayahq.io\n"
source_yaml_url: https://artifacts.apis.io/atalayahq-io/ai-preferences/atalayahq-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Atalaya's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Project Management
- Automation
- Productivity
- Collaboration
---
