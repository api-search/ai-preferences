---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: we may utilize artificial intelligence technology provided by third-party vendors. By using the Services, you acknowledge and agree that we may use artificial intelligence and/or machine learning in our provision of Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://carallel.com
  train_ai:
    stance: prohibited
    text: (k) use the Content of the Digital Tools or the Services for the development of any software program, including but not limited to training a machine learning or artificial intelligence system;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Carallel
provenance_date: '2026-11-09'
provider_name: Carallel
provider_slug: carallel
slug: carallel-ai-preferences
source_date: '2026-11-09'
source_filename: carallel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carallel.com/terms-of-use-agreement/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Carallel\naid: carallel\nurl: https://carallel.com/terms-of-use-agreement/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (k) use the Content of the Digital Tools or the Services for the development of any software program, including\n    but not limited to training a machine learning or artificial intelligence system;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: we may utilize artificial intelligence technology provided by third-party vendors. By using the Services,\n    you acknowledge and agree that we may use artificial intelligence and/or machine\
  \ learning in our provision of\n    Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://carallel.com\n"
source_yaml_url: https://artifacts.apis.io/carallel/ai-preferences/carallel-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Carallel's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Caregiving
- Digital Health
- Platform
- B2B
---
