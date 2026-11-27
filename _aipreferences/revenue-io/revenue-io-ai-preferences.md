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
    text: Revenue utilizes machine learning and generative AI technologies, including conversation analysis, scorecards, opportunity insights, automated coaching, email generation and sentiment analysis
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.revenue.io/llms.txt
    x-probed: https://www.revenue.io
  train_ai:
    stance: allowed
    text: as well as for developing new products and services and training, developing, enhancing, and improving the Revenue AI.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Revenue.io
provenance_date: '2026-11-10'
provider_name: Revenue.io
provider_slug: revenue-io
slug: revenue-io-ai-preferences
source_date: '2026-11-10'
source_filename: revenue-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.revenue.io/msa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Revenue.io\naid: revenue-io\nurl: https://www.revenue.io/msa\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: as well as for developing new products and services and training, developing, enhancing, and improving the\n    Revenue AI.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Revenue utilizes machine learning and generative AI technologies, including conversation analysis, scorecards,\n    opportunity insights, automated coaching, email generation and sentiment analysis\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.revenue.io/llms.txt\n  x-probed: https://www.revenue.io\n"
source_yaml_url: https://artifacts.apis.io/revenue-io/ai-preferences/revenue-io-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Revenue.io's own page on 2026-11-10.
synthetic: false
tags:
- Revenue Intelligence
- Sales Engagement
- Conversation Intelligence
- Revenue Operations
- Call Analytics
- Real-Time Guidance
- CRM Integration
- Salesforce
---
