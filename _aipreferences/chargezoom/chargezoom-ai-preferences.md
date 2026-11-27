---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: This means, among other activities, that you agree not to engage in the practices of screen scraping, database scraping, or any other activity with the purpose of obtaining lists of users or other information.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.chargezoom.com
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
name: Chargezoom
provenance_date: '2026-11-09'
provider_name: Chargezoom
provider_slug: chargezoom
slug: chargezoom-ai-preferences
source_date: '2026-11-09'
source_filename: chargezoom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chargezoom.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chargezoom\naid: chargezoom\nurl: https://www.chargezoom.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: This means, among other activities, that you agree not to engage in the practices of screen scraping, database\n    scraping, or any other activity with the purpose of obtaining lists of users or other information.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.chargezoom.com\n"
source_yaml_url: https://artifacts.apis.io/chargezoom/ai-preferences/chargezoom-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Chargezoom's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Payments
- Automation
- Artificial Intelligence
---
