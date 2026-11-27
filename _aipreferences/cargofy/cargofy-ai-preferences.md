---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: employ automated scripts, scrapers, or web crawlers to extract pricing or routing data from the Platform.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: AI Agents may autonomously bind the Client to commercial terms, rates, and contractual obligations.
  ai_use:
    stance: allowed
    text: The Platform features sophisticated AI Agents designed to automate logistics procurement, documentation, and communication.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://cargofy.com/llms.txt
    x-probed: https://cargofy.com
  train_ai:
    stance: conditional
    text: Cargofy retains the absolute right to utilise this aggregated data to benchmark industry trends, optimise algorithms, and train our proprietary AI machine-learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cargofy
provenance_date: '2026-11-09'
provider_name: Cargofy
provider_slug: cargofy
slug: cargofy-ai-preferences
source_date: '2026-11-09'
source_filename: cargofy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cargofy.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cargofy\naid: cargofy\nurl: https://cargofy.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Cargofy retains the absolute right to utilise this aggregated data to benchmark industry trends, optimise\n    algorithms, and train our proprietary AI machine-learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Platform features sophisticated AI Agents designed to automate logistics procurement, documentation,\n    and communication.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: employ automated scripts, scrapers, or web crawlers to extract pricing or routing data from the Platform.\nagent_purchases:\n  stance: allowed\n  text: AI Agents may autonomously bind the Client to commercial terms, rates, and contractual obligations.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://cargofy.com/llms.txt\n  x-probed: https://cargofy.com\n"
source_yaml_url: https://artifacts.apis.io/cargofy/ai-preferences/cargofy-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Cargofy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Logistics
- Artificial Intelligence
- Digital Workers
- Freight
- Transportation
- Software-as-a-Service
---
