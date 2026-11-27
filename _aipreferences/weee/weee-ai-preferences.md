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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.weee.com/llms.txt
    x-probed: https://www.sayweee.com
  train_ai:
    stance: prohibited
    text: use the Services to train, fine-tune, or create a data set for training or fine-tuning any artificial intelligence or machine learning tool or service
  train_genai:
    stance: prohibited
    text: use AI Output or any portion of the GenAI Features to train or develop other machine learning or artificial intelligence models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Weee
provenance_date: '2026-11-10'
provider_name: Weee
provider_slug: weee
slug: weee-ai-preferences
source_date: '2026-11-10'
source_filename: weee-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.weee.com/en/about/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Weee\naid: weee\nurl: https://www.weee.com/en/about/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use the Services to train, fine-tune, or create a data set for training or fine-tuning any artificial intelligence\n    or machine learning tool or service\ntrain_genai:\n  stance: prohibited\n  text: use AI Output or any portion of the GenAI Features to train or develop other machine learning or artificial\n    intelligence models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.weee.com/llms.txt\n  x-probed: https://www.sayweee.com\n"
source_yaml_url: https://artifacts.apis.io/weee/ai-preferences/weee-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Weee's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Grocery
- E-Commerce
- Food and Beverage
- Delivery
- Retail
- Marketplace
- Asian Groceries
---
