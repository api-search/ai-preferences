---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawler, scraper or other automated means or processes to access, collect data or other content from or otherwise interact with the Good Dog Platform for any purpose
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: information you provide to or through the Good Dog Platform may be processed using AI Tools.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.gooddog.com
  train_ai:
    stance: prohibited
    text: These agreements prohibit the use of Good Dog member data for the purpose of training the provider's artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Good Dog
provenance_date: '2026-11-09'
provider_name: Good Dog
provider_slug: gooddog
slug: gooddog-ai-preferences
source_date: '2026-11-09'
source_filename: gooddog-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gooddog.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Good Dog\naid: gooddog\nurl: https://www.gooddog.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: These agreements prohibit the use of Good Dog member data for the purpose of training the provider's artificial\n    intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: information you provide to or through the Good Dog Platform may be processed using AI Tools.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, crawler, scraper\
  \ or other automated means or processes to access, collect data or\n    other content from or otherwise interact with the Good Dog Platform for any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.gooddog.com\n"
source_yaml_url: https://artifacts.apis.io/gooddog/ai-preferences/gooddog-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Good Dog's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Pets
- Dogs
- Breeders
- Animal Welfare
- Consumer
- Payments
- Pet Insurance
---
