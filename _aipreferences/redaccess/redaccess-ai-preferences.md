---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or launch any automated system (including without limitation, “robots” and “spiders”) to access the Site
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
    x-probed: https://redaccess.io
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
name: Red Access
provenance_date: '2026-11-10'
provider_name: Red Access
provider_slug: redaccess
slug: redaccess-ai-preferences
source_date: '2026-11-10'
source_filename: redaccess-ai-preferences.yml
source_heading: AI Preferences
source_page: https://redaccess.io/wp-content/uploads/2025/09/Terms.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Red Access\naid: redaccess\nurl: https://redaccess.io/wp-content/uploads/2025/09/Terms.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or launch any automated system (including without limitation, “robots” and “spiders”) to access the\n    Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://redaccess.io\n"
source_yaml_url: https://artifacts.apis.io/redaccess/ai-preferences/redaccess-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Red Access's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Cybersecurity
- Secure Service Edge
- Browser Security
- Zero Trust
- Data Loss Prevention
- SSE
---
