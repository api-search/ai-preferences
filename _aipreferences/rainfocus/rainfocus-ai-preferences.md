---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: ensuring that its employees, contractors, vendors, AI tools, agents, and connected systems use the Developer Tools only as authorized
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer will not process personal data through any AI tool or third-party integration unless Customer has all required rights, consents, and contractual protections.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.rainfocus.com
  train_ai:
    stance: conditional
    text: use RainFocus confidential information or non-public technical information to train or improve any AI model without RainFocus's prior written approval;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RainFocus
provenance_date: '2026-11-10'
provider_name: RainFocus
provider_slug: rainfocus
slug: rainfocus-ai-preferences
source_date: '2026-11-10'
source_filename: rainfocus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rainfocus.com/privacy-security/api-terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RainFocus\naid: rainfocus\nurl: https://www.rainfocus.com/privacy-security/api-terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://www.rainfocus.com/privacy-security/api-terms-and-conditions/\n  - https://www.rainfocus.com/privacy-security/terms-of-use/\ntrain_ai:\n  stance: conditional\n  text: use RainFocus confidential information or non-public technical information to train or improve any AI model\n    without RainFocus's prior written approval;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer will not process personal data through\
  \ any AI tool or third-party integration unless Customer has\n    all required rights, consents, and contractual protections.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: ensuring that its employees, contractors, vendors, AI tools, agents, and connected systems use the Developer\n    Tools only as authorized\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rainfocus.com\n"
source_yaml_url: https://artifacts.apis.io/rainfocus/ai-preferences/rainfocus-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from RainFocus's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Event
- Event Management
- Event Marketing
- Registration
- Conferences
- Webinars
- Marketing Technology
- Attendee Data
- MCP
- Agents
- Enterprise Software
- Software-as-a-Service
---
