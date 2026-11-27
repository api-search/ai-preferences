---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using manual or automated software or other means to access, “scrape,” “crawl,” or “spider” any pages that are part of the Website
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: to generate certain responses (collectively, “ Meela Contributions ”) based on the questions, comments, and responses made by you to the Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.meela.ai/llms.txt
    x-probed: https://www.meela.ai
  train_ai:
    stance: allowed
    text: for the purposes of operating, providing, and improving the Services, including to train the Models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Meela
provenance_date: '2026-11-10'
provider_name: Meela
provider_slug: meela
slug: meela-ai-preferences
source_date: '2026-11-10'
source_filename: meela-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.meela.ai/consumer-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Meela\naid: meela\nurl: https://www.meela.ai/consumer-terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: for the purposes of operating, providing, and improving the Services, including to train the Models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: to generate certain responses (collectively, “ Meela Contributions ”) based on the questions, comments,\n    and responses made by you to the Services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using manual or automated\
  \ software or other means to access, “scrape,” “crawl,” or “spider” any pages that\n    are part of the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.meela.ai/llms.txt\n  x-probed: https://www.meela.ai\n"
source_yaml_url: https://artifacts.apis.io/meela/ai-preferences/meela-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Meela's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Ai Apps
- Artificial Intelligence
- Voice AI
- AI Companion
- Senior Care
- Elder Care
- Health
- Wellness
- Transportation
---
