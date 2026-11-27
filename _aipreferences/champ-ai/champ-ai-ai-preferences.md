---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, harvest, or extract data from the Services other than through documented APIs and within rate limits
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
    llms_txt_url: https://www.champ.ai/llms.txt
    x-probed: https://www.champ.ai
  train_ai:
    stance: prohibited
    text: Champ does not use Customer Data to train, fine-tune, or otherwise improve any general-purpose or shared AI/ML model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Champ Ai
provenance_date: '2026-11-09'
provider_name: Champ Ai
provider_slug: champ-ai
slug: champ-ai-ai-preferences
source_date: '2026-11-09'
source_filename: champ-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.champ.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Champ Ai\naid: champ-ai\nurl: https://www.champ.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Champ does not use Customer Data to train, fine-tune, or otherwise improve any general-purpose or shared\n    AI/ML model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, harvest, or extract data from the Services other than through documented APIs and within rate limits\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.champ.ai/llms.txt\n  x-probed: https://www.champ.ai\n"
source_yaml_url: https://artifacts.apis.io/champ-ai/ai-preferences/champ-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Champ Ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Automation
- Business Process Outsourcing
- Workflow Automation
- Document Intelligence
- Voice AI
- Healthcare
---
