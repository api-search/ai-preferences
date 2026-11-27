---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, data scraping, or extraction tool or similar mechanism with respect to the Services.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customer agrees and acknowledge that the Services rely on the use of third party large language models and related artificial intelligence services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.strella.io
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
name: Strella
provenance_date: '2026-11-10'
provider_name: Strella
provider_slug: strella
slug: strella-ai-preferences
source_date: '2026-11-10'
source_filename: strella-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.strella.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Strella\naid: strella\nurl: https://www.strella.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer agrees and acknowledge that the Services rely on the use of third party large language models and\n    related artificial intelligence services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, data scraping, or extraction tool or similar mechanism with respect to the Services.\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.strella.io\n"
source_yaml_url: https://artifacts.apis.io/strella/ai-preferences/strella-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Strella's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Customer Research
- User Research
- Market Research
- Qualitative Research
- AI Interviews
- Insights
---
