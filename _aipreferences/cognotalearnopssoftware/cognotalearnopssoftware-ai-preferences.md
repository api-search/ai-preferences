---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: do anything that would cause, introduce or use web crawlers or scripts or security testing tools
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: The AI Terms available at www.cognota.com/ai-terms (“AI Terms”) specify additional terms and conditions relevant to Customer Data, any software component of the Services, and the management of AI-related settings while using the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cognota.com/llms.txt
    x-probed: https://cognota.com
  train_ai:
    stance: conditional
    text: use the Services to develop, train, or improve any artificial intelligence or machine learning model without Cognota’s prior written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cognotalearnopssoftware
provenance_date: '2026-11-09'
provider_name: Cognotalearnopssoftware
provider_slug: cognotalearnopssoftware
slug: cognotalearnopssoftware-ai-preferences
source_date: '2026-11-09'
source_filename: cognotalearnopssoftware-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cognota.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cognotalearnopssoftware\naid: cognotalearnopssoftware\nurl: https://cognota.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Services to develop, train, or improve any artificial intelligence or machine learning model without\n    Cognota’s prior written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: The AI Terms available at www.cognota.com/ai-terms (“AI Terms”) specify additional terms and conditions\n    relevant to Customer Data, any software component of the Services, and the management of AI-related settings\n\
  \    while using the Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: do anything that would cause, introduce or use web crawlers or scripts or security testing tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cognota.com/llms.txt\n  x-probed: https://cognota.com\n"
source_yaml_url: https://artifacts.apis.io/cognotalearnopssoftware/ai-preferences/cognotalearnopssoftware-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Cognotalearnopssoftware's own page on 2026-11-09.
synthetic: false
tags:
- Learn Ops
- Learning Operations
- Talent Development
- HR Software
- Marketplace
- AI Governance
---
