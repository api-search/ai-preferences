---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, mine, or collect data from the Service without permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You understand emails are processed by AI services for analysis
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://stackenhance.com/llms.txt
    x-probed: https://stackenhance.com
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
name: stackenhance-com
provenance_date: '2026-11-10'
provider_name: stackenhance-com
provider_slug: stackenhance-com
slug: stackenhance-com-ai-preferences
source_date: '2026-11-10'
source_filename: stackenhance-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://stackenhance.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: stackenhance-com\naid: stackenhance-com\nurl: https://stackenhance.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You understand emails are processed by AI services for analysis\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, mine, or collect data from the Service without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://stackenhance.com/llms.txt\n  x-probed: https://stackenhance.com\n"
source_yaml_url: https://artifacts.apis.io/stackenhance-com/ai-preferences/stackenhance-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from stackenhance-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Artificial Intelligence
- Competitive Intelligence
- Advertising
- Software-as-a-Service
---
