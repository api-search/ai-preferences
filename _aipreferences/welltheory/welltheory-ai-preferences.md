---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (q) access the Service via a bot or automated software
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
    llms_txt_url: https://www.welltheory.com/llms.txt
    x-probed: https://www.welltheory.com
  train_ai:
    stance: conditional
    text: We will obtain your separate, affirmative consent before using your health information or session recordings to train AI models, and you may opt out of AI training at any time by contacting us at support@welltheory.com.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: WellTheory
provenance_date: '2026-11-10'
provider_name: WellTheory
provider_slug: welltheory
slug: welltheory-ai-preferences
source_date: '2026-11-10'
source_filename: welltheory-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.welltheory.com/terms/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: WellTheory\naid: welltheory\nurl: https://www.welltheory.com/terms/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: We will obtain your separate, affirmative consent before using your health information or session recordings\n    to train AI models, and you may opt out of AI training at any time by contacting us at support@welltheory.com.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (q) access the Service\
  \ via a bot or automated software\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.welltheory.com/llms.txt\n  x-probed: https://www.welltheory.com\n"
source_yaml_url: https://artifacts.apis.io/welltheory/ai-preferences/welltheory-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from WellTheory's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Healthcare
- Autoimmune
- Telehealth
- Digital Health
- Employee Benefits
---
