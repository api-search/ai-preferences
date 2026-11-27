---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, site search/retrieval application or other manual or automatic device to retrieve, index, "scrape," "data mine" or otherwise gather or access the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Use any portion of the Services in connection with any machine learning or artificial intelligence technologies.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.transcrypts.com/llms.txt
    x-probed: https://www.transcrypts.com
  train_ai:
    stance: prohibited
    text: Use any portion of the Services in connection with any machine learning or artificial intelligence technologies.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TransCrypts
provenance_date: '2026-11-10'
provider_name: TransCrypts
provider_slug: transcrypts
slug: transcrypts-ai-preferences
source_date: '2026-11-10'
source_filename: transcrypts-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.transcrypts.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TransCrypts\naid: transcrypts\nurl: https://www.transcrypts.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any portion of the Services in connection with any machine learning or artificial intelligence technologies.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: Use any portion of the Services in connection with any machine learning or artificial intelligence technologies.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, site search/retrieval application\
  \ or other manual or automatic device to retrieve,\n    index, \"scrape,\" \"data mine\" or otherwise gather or access the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.transcrypts.com/llms.txt\n  x-probed: https://www.transcrypts.com\n"
source_yaml_url: https://artifacts.apis.io/transcrypts/ai-preferences/transcrypts-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from TransCrypts's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cryptocurrency
- Blockchain
- Identity
- Verification
- Credentials
- Background Checks
- Employment Verification
- Self-Sovereign Data
- HIPAA
---
