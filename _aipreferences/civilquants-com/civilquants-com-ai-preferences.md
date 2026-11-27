---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, mass-download, or otherwise extract data or outputs from the Service in volumes inconsistent with normal use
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
    llms_txt_url: https://civilquants.com/llms.txt
    x-probed: https://civilquants.com
  train_ai:
    stance: prohibited
    text: Deliberately extract, scrape, benchmark, or train a machine-learning model on the Service's outputs, prompt content, or templates with the purpose of building a substantially similar product or capability
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CivilQuants
provenance_date: '2026-11-09'
provider_name: CivilQuants
provider_slug: civilquants-com
slug: civilquants-com-ai-preferences
source_date: '2026-11-09'
source_filename: civilquants-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://civilquants.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CivilQuants\naid: civilquants-com\nurl: https://civilquants.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Deliberately extract, scrape, benchmark, or train a machine-learning model on the Service's outputs, prompt\n    content, or templates with the purpose of building a substantially similar product or capability\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, mass-download, or otherwise extract data or outputs from the\
  \ Service in volumes inconsistent with\n    normal use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://civilquants.com/llms.txt\n  x-probed: https://civilquants.com\n"
source_yaml_url: https://artifacts.apis.io/civilquants-com/ai-preferences/civilquants-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from CivilQuants's own page on 2026-11-09.
synthetic: false
tags:
- Civil Engineering
- Quantity Surveying
- Software
- Software-as-a-Service
- Construction
---
