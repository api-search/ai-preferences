---
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, crawler, script, data-mining tool, automated device, manual process, or similar method to access, monitor, copy, scrape, or extract Content or information from the Service without Vivmark’s prior written consent
  agent_onboarding:
    stance: conditional
    text: Accounts may only be set up by an authorized representative of the individual that is the subject of the account and who is of the age of majority.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our Service may contain and/or use artificial intelligence (“AI”) technologies, such as chatbots and digital leasing and resident-services agents
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.equityapartments.com
  train_ai:
    stance: conditional
    text: information provided to our AI Technologies may be used to continuously train our instance of the applicable AI Technology, but will not be used to train third-party instances of large language models
  train_genai:
    stance: conditional
    text: information provided to our AI Technologies may be used to continuously train our instance of the applicable AI Technology, but will not be used to train third-party instances of large language models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Equity Residential
provenance_date: '2026-11-09'
provider_name: Equity Residential
provider_slug: equity-residential
slug: equity-residential-ai-preferences
source_date: '2026-11-09'
source_filename: equity-residential-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.equityapartments.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Equity Residential\naid: equity-residential\nurl: https://www.equityapartments.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: information provided to our AI Technologies may be used to continuously train our instance of the applicable\n    AI Technology, but will not be used to train third-party instances of large language models\ntrain_genai:\n  stance: conditional\n  text: information provided to our AI Technologies may be used to continuously train our instance of the applicable\n    AI Technology, but will not be used to train third-party instances of large language models\n\
  ai_use:\n  stance: allowed\n  text: Our Service may contain and/or use artificial intelligence (“AI”) technologies, such as chatbots and digital\n    leasing and resident-services agents\nagent_onboarding:\n  stance: conditional\n  text: Accounts may only be set up by an authorized representative of the individual that is the subject of the\n    account and who is of the age of majority.\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, crawler, script, data-mining tool, automated device, manual process, or\n    similar method to access, monitor, copy, scrape, or extract Content or information from the Service without\n    Vivmark’s prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.equityapartments.com\n"
source_yaml_url: https://artifacts.apis.io/equity-residential/ai-preferences/equity-residential-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 5 quoted statements, read from Equity Residential's own page on 2026-11-09.
synthetic: false
tags:
- Apartments
- Fortune 500
- Housing
- Multifamily
- Property Management
- Real Estate
- REIT
---
