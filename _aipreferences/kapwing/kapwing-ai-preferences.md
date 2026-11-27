---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Crawling the platform is allowed if done in accordance with our robots.txt file, but scraping the platform is prohibited.
  agent_onboarding:
    stance: conditional
    text: scripting the creation of content or accounts in a way that interferes with or burdens the platform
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
    x-probed: https://www.kapwing.com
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
name: Kapwing
provenance_date: '2026-11-09'
provider_name: Kapwing
provider_slug: kapwing
slug: kapwing-ai-preferences
source_date: '2026-11-09'
source_filename: kapwing-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kapwing.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kapwing\naid: kapwing\nurl: https://www.kapwing.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: scripting the creation of content or accounts in a way that interferes with or burdens the platform\nagent_actions:\n  stance: conditional\n  text: Crawling the platform is allowed if done in accordance with our robots.txt file, but scraping the platform\n    is prohibited.\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.kapwing.com\n"
source_yaml_url: https://artifacts.apis.io/kapwing/ai-preferences/kapwing-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Kapwing's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Media
- Video
- Video Editing
- Content Creation
- Artificial Intelligence
- Plugins
- Software-as-a-Service
---
