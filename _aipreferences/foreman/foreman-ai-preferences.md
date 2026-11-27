---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape or bulk-extract data from the Service other than Client Data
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
    llms_txt_url: https://foreman.co/llms.txt
    x-probed: https://foreman.co
  train_ai:
    stance: conditional
    text: ScoutOut will not use Client Data to train or improve machine-learning models for the benefit of any other client without Client’s written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Foreman
provenance_date: '2026-11-09'
provider_name: Foreman
provider_slug: foreman
slug: foreman-ai-preferences
source_date: '2026-11-09'
source_filename: foreman-ai-preferences.yml
source_heading: AI Preferences
source_page: https://foreman.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Foreman\naid: foreman\nurl: https://foreman.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: ScoutOut will not use Client Data to train or improve machine-learning models for the benefit of any other\n    client without Client’s written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape or bulk-extract data from the Service other than Client Data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://foreman.co/llms.txt\n  x-probed: https://foreman.co\n"
source_yaml_url: https://artifacts.apis.io/foreman/ai-preferences/foreman-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Foreman's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Construction
- Project Management
- Estimating
- Invoicing
- Scheduling
- Contractors
- Artificial Intelligence
---
