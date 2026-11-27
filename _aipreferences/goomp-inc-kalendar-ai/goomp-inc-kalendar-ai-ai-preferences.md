---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools to access the Service (except approved APIs)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Generate AI insights and suggestions based on your data
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://oncockpit.ai
  train_ai:
    stance: prohibited
    text: We NEVER use your data to train our AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Goomp Inc, Kalendar AI
provenance_date: '2026-11-09'
provider_name: Goomp Inc, Kalendar AI
provider_slug: goomp-inc-kalendar-ai
slug: goomp-inc-kalendar-ai-ai-preferences
source_date: '2026-11-09'
source_filename: goomp-inc-kalendar-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://oncockpit.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Goomp Inc, Kalendar AI\naid: goomp-inc-kalendar-ai\nurl: https://oncockpit.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We NEVER use your data to train our AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Generate AI insights and suggestions based on your data\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools to access the Service (except approved APIs)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://oncockpit.ai\n"
source_yaml_url: https://artifacts.apis.io/goomp-inc-kalendar-ai/ai-preferences/goomp-inc-kalendar-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Goomp Inc, Kalendar AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Sales
- Sales Automation
- Outbound
- Lead Generation
- Scheduling
- Agents
- Email
- CRM
---
