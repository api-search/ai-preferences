---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: develop or use any applications or software that interact with our Services without our prior written consent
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
    llms_txt_url: https://vetsource.com/llms.txt
    x-probed: https://vetsource.com
  train_ai:
    stance: conditional
    text: to enhance the functionality, accuracy, and reliability of our AI systems by analyzing session data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: VetSource
provenance_date: '2026-11-10'
provider_name: VetSource
provider_slug: vetsource
slug: vetsource-ai-preferences
source_date: '2026-11-10'
source_filename: vetsource-ai-preferences.yml
source_heading: AI Preferences
source_page: https://assets.vetsource.com/m/4b45c75df5bb0014/original/Pet-Owner-Terms-of-Use.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: VetSource\naid: vetsource\nurl: https://assets.vetsource.com/m/4b45c75df5bb0014/original/Pet-Owner-Terms-of-Use.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to enhance the functionality, accuracy, and reliability of our AI systems by analyzing session data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: develop or use any applications or software that interact with our Services without our prior written consent\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://vetsource.com/llms.txt\n  x-probed: https://vetsource.com\n"
source_yaml_url: https://artifacts.apis.io/vetsource/ai-preferences/vetsource-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from VetSource's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Veterinary
- Pharmacy
- Pet Health
- Practice Management
- Client Engagement
- Data Analytics
---
