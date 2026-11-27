---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use manual or automated software, devices, scripts, redirects, robots, other means or processes to access, “scrape”, “crawl” or “spider” any web pages or other services contained in the Services.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The Services may allow you to connect your 1stCollab account to, or access 1stCollab through, third-party services, including artificial intelligence assistants and platforms such as ChatGPT and Claude
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://1stcollab.com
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
name: 1stCollab
provenance_date: '2026-11-09'
provider_name: 1stCollab
provider_slug: 1stcollab-com
slug: 1stcollab-com-ai-preferences
source_date: '2026-11-09'
source_filename: 1stcollab-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.1stcollab.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 1stCollab\naid: 1stcollab-com\nurl: https://www.1stcollab.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The Services may allow you to connect your 1stCollab account to, or access 1stCollab through, third-party\n    services, including artificial intelligence assistants and platforms such as ChatGPT and Claude\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use manual or automated software,\
  \ devices, scripts, redirects, robots, other means or processes\n    to access, “scrape”, “crawl” or “spider” any web pages or other services contained in the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://1stcollab.com\n"
source_yaml_url: https://artifacts.apis.io/1stcollab-com/ai-preferences/1stcollab-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from 1stCollab's own page on 2026-11-09.
synthetic: false
tags:
- Influencer Marketing
- Artificial Intelligence
- Marketplace
- Software-as-a-Service
- Social Media
---
