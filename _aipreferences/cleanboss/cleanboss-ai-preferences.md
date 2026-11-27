---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, spiders, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: create user accounts by automated means or under false pretenses.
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
    llms_txt_url: https://www.cleanboss.co/llms.txt
    x-probed: https://www.cleanboss.co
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
name: CleanBoss
provenance_date: '2026-11-09'
provider_name: CleanBoss
provider_slug: cleanboss
slug: cleanboss-ai-preferences
source_date: '2026-11-09'
source_filename: cleanboss-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cleanboss.co/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CleanBoss\naid: cleanboss\nurl: https://www.cleanboss.co/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: create user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, spiders, robots, or similar data gathering and extraction tools.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cleanboss.co/llms.txt\n  x-probed: https://www.cleanboss.co\n"
source_yaml_url: https://artifacts.apis.io/cleanboss/ai-preferences/cleanboss-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from CleanBoss's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer Products
- Cleaning
- Eco-friendly
- E-Commerce
---
