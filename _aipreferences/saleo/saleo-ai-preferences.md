---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: In addition, Customer may not access the Services for purposes of monitoring their availability, performance or functionality.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Consensus may share Customer Input with Third-Party AI Providers solely as necessary to provide the AI Features.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: https://www.saleo.io/llms.txt
    x-probed: https://www.saleo.io
  train_ai:
    stance: conditional
    text: Consensus may use such Aggregated Data for purposes of operating Consensus’ business, monitoring performance of the Service, improving the Service (including any AI Features included therein), and/or training and improving AI Models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Saleo
provenance_date: '2026-11-10'
provider_name: Saleo
provider_slug: saleo
slug: saleo-ai-preferences
source_date: '2026-11-10'
source_filename: saleo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://goconsensus.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Saleo\naid: saleo\nurl: https://goconsensus.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Consensus may use such Aggregated Data for purposes of operating Consensus’ business, monitoring performance\n    of the Service, improving the Service (including any AI Features included therein), and/or training and improving\n    AI Models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Consensus may share Customer Input with Third-Party AI Providers solely as necessary to provide the AI Features.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: In addition, Customer may not access the Services for purposes of monitoring their availability, performance\n    or functionality.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://www.saleo.io/llms.txt\n  x-probed: https://www.saleo.io\n"
source_yaml_url: https://artifacts.apis.io/saleo/ai-preferences/saleo-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Saleo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Sales Tech
- Demo Automation
- Sales Enablement
- Presales
- Go-To-Market
- AI Agents
- SCIM
- Identity Provisioning
- SSO
- Interactive Demos
- Product Tours
---
