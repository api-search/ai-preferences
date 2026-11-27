---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (v) use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools, or the like) to “scrape” or download data from any web pages contained in the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Casa utilizes certain artificial intelligence tools in connection with the Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://getcasa.com
  train_ai:
    stance: prohibited
    text: These permissions cover processing on Casa's behalf and do not authorize providers to use Member Data for unrelated purposes, including training their own general-purpose models.
  train_genai:
    stance: prohibited
    text: do not authorize providers to use Member Data for unrelated purposes, including training their own general-purpose models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Casa
provenance_date: '2026-11-09'
provider_name: Casa
provider_slug: casa
slug: casa-ai-preferences
source_date: '2026-11-09'
source_filename: casa-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getcasa.com/legal/mtou
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Casa\naid: casa\nurl: https://getcasa.com/legal/mtou\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: These permissions cover processing on Casa's behalf and do not authorize providers to use Member Data for\n    unrelated purposes, including training their own general-purpose models.\ntrain_genai:\n  stance: prohibited\n  text: do not authorize providers to use Member Data for unrelated purposes, including training their own general-purpose\n    models\nai_use:\n  stance: allowed\n  text: Casa utilizes certain artificial intelligence tools in connection with the Services\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (v) use any manual or automated software, devices or other processes (including but not limited to spiders,\n    robots, scrapers, crawlers, avatars, data mining tools, or the like) to “scrape” or download data from any web\n    pages contained in the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://getcasa.com\n"
source_yaml_url: https://artifacts.apis.io/casa/ai-preferences/casa-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Casa's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Home Services
- Home Management
- Property Management
- Concierge
- Maintenance
- Membership
---
