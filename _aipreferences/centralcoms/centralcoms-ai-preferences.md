---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Harvest or scrape data from the Service, or use it to develop a competing product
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
    llms_txt_url: https://www.centralcoms.com/llms.txt
    x-probed: https://centralcoms.com
  train_ai:
    stance: prohibited
    text: We do not sell Customer Data and do not permit our AI providers to train their models on it
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CentralComs
provenance_date: '2026-11-09'
provider_name: CentralComs
provider_slug: centralcoms
slug: centralcoms-ai-preferences
source_date: '2026-11-09'
source_filename: centralcoms-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.centralcoms.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CentralComs\naid: centralcoms\nurl: https://www.centralcoms.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not sell Customer Data and do not permit our AI providers to train their models on it\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Harvest or scrape data from the Service, or use it to develop a competing product\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.centralcoms.com/llms.txt\n  x-probed: https://centralcoms.com\n"
source_yaml_url: https://artifacts.apis.io/centralcoms/ai-preferences/centralcoms-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from CentralComs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Property Management
- Real Estate Technology
- PropTech
- AI Agents
- Maintenance Coordination
- Leasing
- Vendor Coordination
- Y Combinator
---
