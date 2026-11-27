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
    stance: conditional
    text: By using the AI Features, the User expressly acknowledges and accepts that certain data may be transmitted to these third-party providers for the purpose of processing and generating outputs.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://rayon.design
  train_ai:
    stance: conditional
    text: Public Models. The User acknowledges and agrees that any Model or content that the User has designated as Public on the Platform may be used by Rayon, free of charge, for the training, improvement, and evaluation of Rayon Models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rayon
provenance_date: '2026-11-10'
provider_name: Rayon
provider_slug: rayon
slug: rayon-ai-preferences
source_date: '2026-11-10'
source_filename: rayon-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rayon.design/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rayon\naid: rayon\nurl: https://www.rayon.design/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Public Models. The User acknowledges and agrees that any Model or content that the User has designated as\n    Public on the Platform may be used by Rayon, free of charge, for the training, improvement, and evaluation of\n    Rayon Models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: By using the AI Features, the User expressly acknowledges and accepts that certain data may be transmitted\n    to these third-party providers for the\
  \ purpose of processing and generating outputs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://rayon.design\n"
source_yaml_url: https://artifacts.apis.io/rayon/ai-preferences/rayon-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Rayon's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise
- Artificial Intelligence
- CAD
- Architecture
- Design
- BIM
- Interior Design
- Collaboration
---
