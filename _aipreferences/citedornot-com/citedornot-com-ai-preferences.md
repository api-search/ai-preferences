---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated scripts, bots, or other means to access the Service beyond its intended API.
  agent_onboarding:
    stance: prohibited
    text: You may not share your account with others, create accounts by automated means, or register under false pretences.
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
    llms_txt_url: https://citedornot.com/llms.txt
    x-probed: https://citedornot.com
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
name: CitedOrNot
provenance_date: '2026-11-09'
provider_name: CitedOrNot
provider_slug: citedornot-com
slug: citedornot-com-ai-preferences
source_date: '2026-11-09'
source_filename: citedornot-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://citedornot.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CitedOrNot\naid: citedornot-com\nurl: https://citedornot.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You may not share your account with others, create accounts by automated means, or register under false\n    pretences.\nagent_actions:\n  stance: prohibited\n  text: Use automated scripts, bots, or other means to access the Service beyond its intended API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://citedornot.com/llms.txt\n  x-probed: https://citedornot.com\n"
source_yaml_url: https://artifacts.apis.io/citedornot-com/ai-preferences/citedornot-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from CitedOrNot's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketing
- Brands
- Analytics
- Visibility
---
