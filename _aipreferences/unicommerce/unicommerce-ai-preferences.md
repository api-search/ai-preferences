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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://unicommerce.com/llms.txt
    x-probed: https://unicommerce.com
  train_ai:
    stance: allowed
    text: Unicommerce may utilize Customer Data that is gathered or derived from the use of the Services for the purposes of providing, maintaining, and improving its technology, including developing or training artificial intelligence (“AI”) models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Unicommerce
provenance_date: '2026-11-10'
provider_name: Unicommerce
provider_slug: unicommerce
slug: unicommerce-ai-preferences
source_date: '2026-11-10'
source_filename: unicommerce-ai-preferences.yml
source_heading: AI Preferences
source_page: https://unicommerce.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Unicommerce\naid: unicommerce\nurl: https://unicommerce.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Unicommerce may utilize Customer Data that is gathered or derived from the use of the Services for the purposes\n    of providing, maintaining, and improving its technology, including developing or training artificial intelligence\n    (“AI”) models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n \
  \ stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://unicommerce.com/llms.txt\n  x-probed: https://unicommerce.com\n"
source_yaml_url: https://artifacts.apis.io/unicommerce/ai-preferences/unicommerce-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Unicommerce's own page on 2026-11-10.
synthetic: false
tags:
- Company
- E-Commerce
- Software-as-a-Service
- Order Management
- Warehouse Management
---
