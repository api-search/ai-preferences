---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: accessing or searching or attempting to access or search the Services by any means (automated or otherwise) other than through our currently available, published interfaces provided by Abre, unless specifically allowed in a separate agreement with Abre (scraping the Services without prior consent is expressly prohibited)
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
    x-probed: https://abre.com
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
name: Abre
provenance_date: '2026-11-09'
provider_name: Abre
provider_slug: abre
slug: abre-ai-preferences
source_date: '2026-11-09'
source_filename: abre-ai-preferences.yml
source_heading: AI Preferences
source_page: https://abre.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Abre\naid: abre\nurl: https://abre.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: accessing or searching or attempting to access or search the Services by any means (automated or otherwise)\n    other than through our currently available, published interfaces provided by Abre, unless specifically allowed\n    in a separate agreement with Abre (scraping the Services without\
  \ prior consent is expressly prohibited)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://abre.com\n"
source_yaml_url: https://artifacts.apis.io/abre/ai-preferences/abre-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Abre's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Education
- K-12
- EdTech
- Education Data
- Student Information Systems
- Rostering
- Interoperability
- OneRoster
- Analytics
- Dashboards
- SSO
---
