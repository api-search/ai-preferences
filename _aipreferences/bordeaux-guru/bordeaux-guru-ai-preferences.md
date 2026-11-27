---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Copying, scraping, redistribution, resale or machine extraction of the content without written permission is prohibited.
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
    content_signals: true
    llms_txt_url: https://bordeaux.guru/llms.txt
    x-probed: https://bordeaux.guru
  train_ai:
    stance: prohibited
    text: Copying, scraping, redistribution, resale or machine extraction of the content without written permission is prohibited.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: bordeaux.guru
provenance_date: '2026-11-09'
provider_name: bordeaux.guru
provider_slug: bordeaux-guru
slug: bordeaux-guru-ai-preferences
source_date: '2026-11-09'
source_filename: bordeaux-guru-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bordeaux.guru/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: bordeaux.guru\naid: bordeaux-guru\nurl: https://bordeaux.guru/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Copying, scraping, redistribution, resale or machine extraction of the content without written permission\n    is prohibited.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Copying, scraping, redistribution, resale or machine extraction of the content without written permission\n    is prohibited.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://bordeaux.guru/llms.txt\n  x-probed: https://bordeaux.guru\n"
source_yaml_url: https://artifacts.apis.io/bordeaux-guru/ai-preferences/bordeaux-guru-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from bordeaux.guru's own page on 2026-11-09.
synthetic: false
tags:
- Wine
- Vintage
- En Primeur
- Data
- Analytics
- Company
---
