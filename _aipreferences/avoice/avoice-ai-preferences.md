---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://www.avoice.co/llms.txt
    x-probed: https://avoice.co
  train_ai:
    stance: conditional
    text: Customer may, at its sole discretion, opt in to Avoice's Improvement Program.
  train_genai:
    stance: prohibited
    text: Avoice will not use Customer Content, or any Outputs generated from Customer Content, to train, retrain, fine-tune, adapt, or improve any generalized or shared machine learning model, large language model, foundation model, or similar artificial intelligence model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Avoice
provenance_date: '2026-11-09'
provider_name: Avoice
provider_slug: avoice
slug: avoice-ai-preferences
source_date: '2026-11-09'
source_filename: avoice-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.avoice.co/terms-of-services
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Avoice\naid: avoice\nurl: https://www.avoice.co/terms-of-services\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer may, at its sole discretion, opt in to Avoice's Improvement Program.\ntrain_genai:\n  stance: prohibited\n  text: Avoice will not use Customer Content, or any Outputs generated from Customer Content, to train, retrain,\n    fine-tune, adapt, or improve any generalized or shared machine learning model, large language model, foundation\n    model, or similar artificial intelligence model.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.avoice.co/llms.txt\n  x-probed: https://avoice.co\n"
source_yaml_url: https://artifacts.apis.io/avoice/ai-preferences/avoice-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Avoice's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Architecture
- Engineering
- AECO
- AI Agents
- Design Automation
- Specification
- Construction Administration
- Productivity
- Y Combinator
---
