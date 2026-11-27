---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'Automated Use of the Platform: Users are prohibited from using automated systems or bots to scrape or access the Ceartas platform, unless explicitly authorized by Ceartas.'
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.ceartas.io/llms.txt
    x-probed: https://ceartas.io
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
name: Ceartas
provenance_date: '2026-11-09'
provider_name: Ceartas
provider_slug: ceartas
slug: ceartas-ai-preferences
source_date: '2026-11-09'
source_filename: ceartas-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ceartas.io/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ceartas\naid: ceartas\nurl: https://www.ceartas.io/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: 'Automated Use of the Platform: Users are prohibited from using automated systems or bots to scrape or access\n    the Ceartas platform, unless explicitly authorized by Ceartas.'\nagent_purchases:\n  stance: prohibited\n\
  \  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.ceartas.io/llms.txt\n  x-probed: https://ceartas.io\n"
source_yaml_url: https://artifacts.apis.io/ceartas/ai-preferences/ceartas-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Ceartas's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Content Protection
- Brand Protection
- DMCA
- Anti-Piracy
- Deepfake Removal
- Creator Economy
- Trust and Safety
- Ireland
- Artificial Intelligence
---
