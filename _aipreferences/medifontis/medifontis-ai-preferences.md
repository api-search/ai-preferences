---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Usa l’automazione tramite interfacce documentate o con il nostro permesso.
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
    llms_txt_url: https://www.medifontis.com/llms.txt
    x-probed: https://www.medifontis.com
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
name: Medifontis
provenance_date: '2026-11-10'
provider_name: Medifontis
provider_slug: medifontis
slug: medifontis-ai-preferences
source_date: '2026-11-10'
source_filename: medifontis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.medifontis.com/it/it/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Medifontis\naid: medifontis\nurl: https://www.medifontis.com/it/it/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Usa l’automazione tramite interfacce documentate o con il nostro permesso.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.medifontis.com/llms.txt\n  x-probed: https://www.medifontis.com\n"
source_yaml_url: https://artifacts.apis.io/medifontis/ai-preferences/medifontis-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Medifontis's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- FDA
- Drugs
---
