---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any chatbot, robot, spider or other automatic device including maliciausnatrificial intelligence tools, process or means to access the Site for any purpose, including monitoring or copying any of the Content on the Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We may use Artificial Intelligence tools and biometric tools in providing Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.obieinsurance.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Obie
provenance_date: '2026-11-10'
provider_name: Obie
provider_slug: obieinsurance-com
slug: obieinsurance-com-ai-preferences
source_date: '2026-11-10'
source_filename: obieinsurance-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.obieinsurance.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Obie\naid: obieinsurance-com\nurl: https://www.obieinsurance.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We may use Artificial Intelligence tools and biometric tools in providing Services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any chatbot, robot, spider or other automatic device including maliciausnatrificial intelligence tools,\n    process or means to access the Site for any purpose, including monitoring\
  \ or copying any of the Content on the\n    Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.obieinsurance.com\n"
source_yaml_url: https://artifacts.apis.io/obieinsurance-com/ai-preferences/obieinsurance-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Obie's own page on 2026-11-10.
synthetic: false
tags:
- Insurance
- Real Estate
- Fintech
- Landlords
- Investor
---
