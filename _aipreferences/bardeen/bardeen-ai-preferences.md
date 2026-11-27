---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or download content from the Services using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by Bardeen or other generally available third-party web browsers;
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
    x-probed: https://www.bardeen.ai
  train_ai:
    stance: allowed
    text: in connection with operating, improving (including for training, optimizing, and developing), and providing the Services and any other Bardeen products or services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bardeen
provenance_date: '2026-11-09'
provider_name: Bardeen
provider_slug: bardeen
slug: bardeen-ai-preferences
source_date: '2026-11-09'
source_filename: bardeen-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bardeen.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bardeen\naid: bardeen\nurl: https://www.bardeen.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: in connection with operating, improving (including for training, optimizing, and developing), and providing\n    the Services and any other Bardeen products or services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or download content from the Services using any engine, software,\n    tool,\
  \ agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other\n    than the software and/or search agents provided by Bardeen or other generally available third-party web browsers;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bardeen.ai\n"
source_yaml_url: https://artifacts.apis.io/bardeen/ai-preferences/bardeen-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Bardeen's own page on 2026-11-09.
synthetic: false
tags:
- AI Automation
- Workflow Automation
- Web Scraping
- Data Enrichment
- Browser Extension
- Sales Automation
- No-Code
- Go-To-Market
---
