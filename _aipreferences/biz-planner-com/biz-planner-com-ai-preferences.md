---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Operating computer applications or any other means, including Crawlers, Robots software, etc., for searching, scanning, copying, or automatically retrieving content from the Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: An AI tool for analyzing financial data, obtaining business insights, and Q&A in natural language.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://biz-planner.com/llms.txt
    x-probed: https://biz-planner.com
  train_ai:
    stance: prohibited
    text: The AI provider does not use data sent through the commercial API for model training.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BizPlanner
provenance_date: '2026-11-09'
provider_name: BizPlanner
provider_slug: biz-planner-com
slug: biz-planner-com-ai-preferences
source_date: '2026-11-09'
source_filename: biz-planner-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://biz-planner.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BizPlanner\naid: biz-planner-com\nurl: https://biz-planner.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: The AI provider does not use data sent through the commercial API for model training.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: An AI tool for analyzing financial data, obtaining business insights, and Q&A in natural language.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Operating computer applications or any other means, including Crawlers, Robots software, etc., for searching,\n\
  \    scanning, copying, or automatically retrieving content from the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://biz-planner.com/llms.txt\n  x-probed: https://biz-planner.com\n"
source_yaml_url: https://artifacts.apis.io/biz-planner-com/ai-preferences/biz-planner-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from BizPlanner's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Artificial Intelligence
- Simulation
- Entrepreneurship
- Software-as-a-Service
---
