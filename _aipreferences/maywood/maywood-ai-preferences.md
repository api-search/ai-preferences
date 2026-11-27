---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (vii) bypass or breach any security device or protection used by the Platform or access or use the Platform other than by an Authorized User through the use of valid access credentials;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customer may provide Customer Data via the Platform and receive outputs from the Platform based on that Customer Data
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.maywoodai.com
  train_ai:
    stance: prohibited
    text: Maywood will only use Customer Data as necessary to provide Customer with the Platform, comply with applicable law, and enforce Maywood's policies.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Maywood
provenance_date: '2026-11-10'
provider_name: Maywood
provider_slug: maywood
slug: maywood-ai-preferences
source_date: '2026-11-10'
source_filename: maywood-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.maywoodai.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Maywood\naid: maywood\nurl: https://www.maywoodai.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Maywood will only use Customer Data as necessary to provide Customer with the Platform, comply with applicable\n    law, and enforce Maywood's policies.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer may provide Customer Data via the Platform and receive outputs from the Platform based on that\n    Customer Data\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (vii) bypass\
  \ or breach any security device or protection used by the Platform or access or use the Platform\n    other than by an Authorized User through the use of valid access credentials;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.maywoodai.com\n"
source_yaml_url: https://artifacts.apis.io/maywood/ai-preferences/maywood-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Maywood's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Investment Banking
- Financial Services
- Fintech
- Mergers and Acquisitions
- Deal Execution
- Compliance
- Software-as-a-Service
- Y Combinator
---
