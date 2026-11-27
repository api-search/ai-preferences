---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, or other automated means to access the Platform for any purpose without our express written permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Cambly uses artificial intelligence (AI) technologies to enhance our Services and the learning experience, including in connection with our chatbots and your tutoring sessions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.cambly.com
  train_ai:
    stance: conditional
    text: you may opt out of artificial intelligence systems being trained on your personal information, or Recordings that involve you, or opt out of Cambly sharing the foregoing with our Partners and Collaborators
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cambly
provenance_date: '2026-11-09'
provider_name: Cambly
provider_slug: cambly
slug: cambly-ai-preferences
source_date: '2026-11-09'
source_filename: cambly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cambly.com/legal/user_agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cambly\naid: cambly\nurl: https://www.cambly.com/legal/user_agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: you may opt out of artificial intelligence systems being trained on your personal information, or Recordings\n    that involve you, or opt out of Cambly sharing the foregoing with our Partners and Collaborators\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Cambly uses artificial intelligence (AI) technologies to enhance our Services and the learning experience,\n    including in connection with our chatbots and your tutoring sessions.\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, or other automated means to access the Platform for any purpose without\n    our express written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cambly.com\n"
source_yaml_url: https://artifacts.apis.io/cambly/ai-preferences/cambly-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Cambly's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Education
- Language Learning
- EdTech
- Tutoring
- Video
- Marketplace
---
