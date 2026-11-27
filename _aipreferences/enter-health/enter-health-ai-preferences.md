---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, off-line reader, data mining tool, data gathering or extraction tool, or any other automated means to access the Service in a manner that sends more request messages to the servers running the Service than a human can reasonably produce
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
    llms_txt_url: null
    x-probed: https://enter.health
  train_ai:
    stance: prohibited
    text: use any content available on or via the Service (including any caption information, keywords, or other metadata) for any machine learning and/or artificial intelligence training or development purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Romit
provenance_date: '2026-11-09'
provider_name: Romit
provider_slug: enter-health
slug: enter-health-ai-preferences
source_date: '2026-11-09'
source_filename: enter-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.enter.health/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Romit\naid: enter-health\nurl: https://www.enter.health/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use any content available on or via the Service (including any caption information, keywords, or other metadata)\n    for any machine learning and/or artificial intelligence training or development purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, off-line reader,\
  \ data mining tool, data gathering or extraction tool, or\n    any other automated means to access the Service in a manner that sends more request messages to the servers\n    running the Service than a human can reasonably produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://enter.health\n"
source_yaml_url: https://artifacts.apis.io/enter-health/ai-preferences/enter-health-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Romit's own page on 2026-11-09.
synthetic: false
tags:
- Revenue Cycle Management
- Healthcare
- Artificial Intelligence
- Billing
- Claims
- Payments
---
