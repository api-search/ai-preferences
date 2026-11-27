---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated scripts to collect information from or otherwise interact with Non-PSci Applications or the Services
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
    llms_txt_url: null
    x-probed: https://www.procurementsciences.com
  train_ai:
    stance: prohibited
    text: PSci shall not use any Customer Data to train any AI technology that PSci makes available for use by Customer.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Procurement Sciences
provenance_date: '2026-11-10'
provider_name: Procurement Sciences
provider_slug: procurement-sciences
slug: procurement-sciences-ai-preferences
source_date: '2026-11-10'
source_filename: procurement-sciences-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.procurementsciences.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Procurement Sciences\naid: procurement-sciences\nurl: https://www.procurementsciences.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: PSci shall not use any Customer Data to train any AI technology that PSci makes available for use by Customer.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated scripts to collect information from or otherwise interact with Non-PSci Applications or the\n    Services\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.procurementsciences.com\n"
source_yaml_url: https://artifacts.apis.io/procurement-sciences/ai-preferences/procurement-sciences-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Procurement Sciences's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cloud Saas
- Artificial Intelligence
- Government
- GovTech
- GovCon
- Public Sector
- Procurement
- Proposal Automation
- Capture Management
---
