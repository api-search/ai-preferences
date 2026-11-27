---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use the Services as an open proxy or for unauthorized web scraping.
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
    llms_txt_url: https://www.serverless.com/llms.txt
    x-probed: https://www.serverless.com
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
name: Serverless
provenance_date: '2026-11-10'
provider_name: Serverless
provider_slug: serverless
slug: serverless-ai-preferences
source_date: '2026-11-10'
source_filename: serverless-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.serverless.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Serverless\naid: serverless\nurl: https://www.serverless.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use the Services as an open proxy or for unauthorized web scraping.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.serverless.com/llms.txt\n  x-probed: https://www.serverless.com\n"
source_yaml_url: https://artifacts.apis.io/serverless/ai-preferences/serverless-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Serverless's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Serverless
- Infrastructure as Code
- Developer Tools
- AWS Lambda
- Deployment
- Cloud
- CLI
---
