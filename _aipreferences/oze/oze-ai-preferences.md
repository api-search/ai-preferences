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
    text: We have integrated ChatGPT, an AI language model developed by OpenAI, into our analytics section to enhance user experience by providing advanced insights. By using this feature, you acknowledge and agree that your interactions may be processed by ChatGPT.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://getoze.com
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
name: Oze
provenance_date: '2026-11-10'
provider_name: Oze
provider_slug: oze
slug: oze-ai-preferences
source_date: '2026-11-10'
source_filename: oze-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getoze.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Oze\naid: oze\nurl: https://getoze.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We have integrated ChatGPT, an AI language model developed by OpenAI, into our analytics section to enhance\n    user experience by providing advanced insights. By using this feature, you acknowledge and agree that your interactions\n    may be processed by ChatGPT.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://getoze.com\n"
source_yaml_url: https://artifacts.apis.io/oze/ai-preferences/oze-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Oze's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Small Business
- Bookkeeping
- Invoicing
- Lending
- Africa
---
