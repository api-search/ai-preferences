---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools, scrapers, bots, or crawlers to access or extract content from this Website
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
    llms_txt_url: https://zeroeyes.com/llms.txt
    x-probed: https://zeroeyes.com
  train_ai:
    stance: prohibited
    text: Use the Website or any content to train, develop, or improve machine learning models or artificial intelligence systems or as part of a dataset used for artificial intelligence or automated systems
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ZeroEyes
provenance_date: '2026-11-10'
provider_name: ZeroEyes
provider_slug: zeroeyes
slug: zeroeyes-ai-preferences
source_date: '2026-11-10'
source_filename: zeroeyes-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zeroeyes.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ZeroEyes\naid: zeroeyes\nurl: https://zeroeyes.com/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Website or any content to train, develop, or improve machine learning models or artificial intelligence\n    systems or as part of a dataset used for artificial intelligence or automated systems\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools, scrapers, bots, or crawlers to access or extract content from\
  \ this Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://zeroeyes.com/llms.txt\n  x-probed: https://zeroeyes.com\n"
source_yaml_url: https://artifacts.apis.io/zeroeyes/ai-preferences/zeroeyes-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ZeroEyes's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Physical Security
- Artificial Intelligence
- Computer Vision
- Video Surveillance
- Weapons Detection
- Public Safety
- Education
- Government
- Smart Cities
---
