---
claim_count: 1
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
    text: If your District enables any artificial intelligence features in the Subscription Services, your use of any such features is subject to the ParentSquare AI Terms
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.remind.com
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
name: Remind
provenance_date: '2026-11-10'
provider_name: Remind
provider_slug: remind
slug: remind-ai-preferences
source_date: '2026-11-10'
source_filename: remind-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.remind.com/terms/parentsquare-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Remind\naid: remind\nurl: https://www.remind.com/terms/parentsquare-terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If your District enables any artificial intelligence features in the Subscription Services, your use of\n    any such features is subject to the ParentSquare AI Terms\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.remind.com\n"
source_yaml_url: https://artifacts.apis.io/remind/ai-preferences/remind-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Remind's own page on 2026-11-10.
synthetic: false
tags:
- Messaging
- Communications
- Education
- K-12
- School Communication
- Parent Engagement
- Teacher Messaging
- SMS
- Translation
- OAuth
- Webhook
- Share SDK
- Parent Square
- Authentication
---
