---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: index, scrape, spider, or in any non-transitory manner store or cache information from Numerade or disseminate malware.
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
    llms_txt_url: https://www.numerade.com/llms.txt
    x-probed: https://www.numerade.com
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
name: Numerade
provenance_date: '2026-11-10'
provider_name: Numerade
provider_slug: numerade
slug: numerade-ai-preferences
source_date: '2026-11-10'
source_filename: numerade-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.numerade.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Numerade\naid: numerade\nurl: https://www.numerade.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: index, scrape, spider, or in any non-transitory manner store or cache information from Numerade or disseminate\n    malware.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.numerade.com/llms.txt\n\
  \  x-probed: https://www.numerade.com\n"
source_yaml_url: https://artifacts.apis.io/numerade/ai-preferences/numerade-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Numerade's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Education
- EdTech
- STEM
- Tutoring
- Video Courses
- Artificial Intelligence
---
