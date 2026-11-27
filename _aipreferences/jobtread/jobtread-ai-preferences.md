---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any software, devices, scripts, crawlers, robots, or other automated processes to copy, scrape, or systematically acquire any content contained within the Service without the express written consent of JobTread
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
    aipref_header: null
    content_signals: null
    llms_txt_url: https://www.jobtread.com/llms.txt
    x-probed: https://jobtread.com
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
name: JobTread
provenance_date: '2026-11-09'
provider_name: JobTread
provider_slug: jobtread
slug: jobtread-ai-preferences
source_date: '2026-11-09'
source_filename: jobtread-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.jobtread.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: JobTread\naid: jobtread\nurl: https://www.jobtread.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any software, devices, scripts, crawlers, robots, or other automated processes to copy, scrape, or systematically\n    acquire any content contained within the Service without the express written consent of JobTread\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://www.jobtread.com/llms.txt\n  x-probed: https://jobtread.com\n"
source_yaml_url: https://artifacts.apis.io/jobtread/ai-preferences/jobtread-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from JobTread's own page on 2026-11-09.
synthetic: false
tags:
- Construction
- Estimating
- Project Management
- Software-as-a-Service
- Finance
---
