---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use of any manual or automated software, devices, or other processes to "crawl" or "spider" any web pages contained in the Website
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: From time to time, Company may use artificial intelligence or automated tools to enhance the Service, including for features such as session summaries, chat interactions, and user support.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.varsitytutors.com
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
name: Varsity Tutors
provenance_date: '2026-11-10'
provider_name: Varsity Tutors
provider_slug: varsity-tutors
slug: varsity-tutors-ai-preferences
source_date: '2026-11-10'
source_filename: varsity-tutors-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.varsitytutors.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Varsity Tutors\naid: varsity-tutors\nurl: https://www.varsitytutors.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: From time to time, Company may use artificial intelligence or automated tools to enhance the Service, including\n    for features such as session summaries, chat interactions, and user support.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use of any manual or automated software, devices, or other\
  \ processes to \"crawl\" or \"spider\" any web pages\n    contained in the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.varsitytutors.com\n"
source_yaml_url: https://artifacts.apis.io/varsity-tutors/ai-preferences/varsity-tutors-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Varsity Tutors's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Education
- EdTech
- E-Learning
- Tutoring
- Test Preparation
- K-12
- Live Classes
- Rostering
- SSO
- Artificial Intelligence
---
