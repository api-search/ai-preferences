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
    stance: allowed
    text: Customer acknowledges that certain Services may incorporate Generative AI functionality provided by third-party vendors.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.blackcrow.ai/llms.txt
    x-probed: https://www.blackcrow.ai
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
name: Black Crow AI
provenance_date: '2026-11-09'
provider_name: Black Crow AI
provider_slug: black-crow-ai
slug: black-crow-ai-ai-preferences
source_date: '2026-11-09'
source_filename: black-crow-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.blackcrow.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Black Crow AI\naid: black-crow-ai\nurl: https://www.blackcrow.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer acknowledges that certain Services may incorporate Generative AI functionality provided by third-party\n    vendors.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.blackcrow.ai/llms.txt\n  x-probed: https://www.blackcrow.ai\n"
source_yaml_url: https://artifacts.apis.io/black-crow-ai/ai-preferences/black-crow-ai-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Black Crow AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Commerce
- Artificial Intelligence
- Machine Learning
- Marketing
- Advertising
- Personalization
- Conversion Optimization
- Analytics
- Event Ingest
- Tag Management
- Shopify
---
