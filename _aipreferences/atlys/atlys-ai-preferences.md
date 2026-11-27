---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any automated means, including bots, scrapers, or crawlers, to access or use the Services without the Company’s prior written consent, except as permitted by standard search engine indexing practices.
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
    llms_txt_url: https://www.atlys.com/llms.txt
    x-probed: https://www.atlys.com
  train_ai:
    stance: conditional
    text: the Company may use User Content to improve and enhance its products and services, including through training, testing, and development of algorithms, models, and systems, provided that such use is in compliance with applicable law.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Atlys
provenance_date: '2026-11-09'
provider_name: Atlys
provider_slug: atlys
slug: atlys-ai-preferences
source_date: '2026-11-09'
source_filename: atlys-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.atlys.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atlys\naid: atlys\nurl: https://www.atlys.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: the Company may use User Content to improve and enhance its products and services, including through training,\n    testing, and development of algorithms, models, and systems, provided that such use is in compliance with applicable\n    law.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use any automated means, including bots, scrapers, or crawlers,\
  \ to access or use the Services without the\n    Company’s prior written consent, except as permitted by standard search engine indexing practices.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.atlys.com/llms.txt\n  x-probed: https://www.atlys.com\n"
source_yaml_url: https://artifacts.apis.io/atlys/ai-preferences/atlys-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Atlys's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Travel
- Visa
- Immigration
- Travel Technology
- Consumer
- Mobile
- Enterprise
---
