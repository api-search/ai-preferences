---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use manual or automated software, devices, or other processes to "crawl" or "spider" any page of the Sites.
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
    x-probed: https://diy.org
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
name: DIY
provenance_date: '2026-11-09'
provider_name: DIY
provider_slug: diy
slug: diy-ai-preferences
source_date: '2026-11-09'
source_filename: diy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.diy.org/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DIY\naid: diy\nurl: https://www.diy.org/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use manual or automated software, devices, or other processes to \"crawl\" or \"spider\" any page of the Sites.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://diy.org\n"
source_yaml_url: https://artifacts.apis.io/diy/ai-preferences/diy-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from DIY's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- EdTech
- Kids
- Coding
- Games
- Artificial Intelligence
- Education
- Creativity
- Learning
---
