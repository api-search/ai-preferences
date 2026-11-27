---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any data mining, bots, spiders, automated tools or similar data gathering and extraction methods, directly or indirectly, on a Site or to collect any information from a Site or any other user of a Site;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our Services may include the use artificial intelligence technology
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.sondermind.com/llms.txt
    x-probed: https://www.sondermind.com
  train_ai:
    stance: conditional
    text: Data collected through Covered AI Features is not used for advertising or for training third-party AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sondermind
provenance_date: '2026-11-10'
provider_name: Sondermind
provider_slug: sondermind
slug: sondermind-ai-preferences
source_date: '2026-11-10'
source_filename: sondermind-ai-preferences.yml
source_heading: AI Preferences
source_page: https://privacy.sondermind.com/policies/en/?name=terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sondermind\naid: sondermind\nurl: https://privacy.sondermind.com/policies/en/?name=terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Data collected through Covered AI Features is not used for advertising or for training third-party AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our Services may include the use artificial intelligence technology\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any data mining, bots, spiders, automated tools or similar\
  \ data gathering and extraction methods, directly\n    or indirectly, on a Site or to collect any information from a Site or any other user of a Site;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sondermind.com/llms.txt\n  x-probed: https://www.sondermind.com\n"
source_yaml_url: https://artifacts.apis.io/sondermind/ai-preferences/sondermind-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Sondermind's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Mental Health
- Healthcare
- Telehealth
- Therapy
- Psychiatry
- Behavioral Health
- Digital Health
- HIPAA
---
