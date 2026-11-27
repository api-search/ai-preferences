---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (v) use manual or automated software, devices, or other processes to "crawl" or "spider" any page of the Site; (vi) harvest or scrape any Content from the Services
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
    x-probed: https://instapaper.com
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
name: Instapaper
provenance_date: '2026-11-09'
provider_name: Instapaper
provider_slug: instapaper
slug: instapaper-ai-preferences
source_date: '2026-11-09'
source_filename: instapaper-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.instapaper.com/about-legal/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Instapaper\naid: instapaper\nurl: https://www.instapaper.com/about-legal/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (v) use manual or automated software, devices, or other processes to \"crawl\" or \"spider\" any page of the\n    Site; (vi) harvest or scrape any Content from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://instapaper.com\n"
source_yaml_url: https://artifacts.apis.io/instapaper/ai-preferences/instapaper-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Instapaper's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Read-it-later
- Productivity
- Web Service
- Bookmarking
---
