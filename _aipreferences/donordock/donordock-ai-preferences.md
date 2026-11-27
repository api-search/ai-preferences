---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Customer-Connected AI Tools can only access and act on data within the permissions of the DonorDock user who authorized them.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: DonorDock may process Customer Content through AI Services to deliver features such as natural-language generation, data insights, and content suggestions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.donordock.com/llms.txt
    x-probed: https://donordock.com
  train_ai:
    stance: conditional
    text: DonorDock will not use Customer Content submitted to AI Services to train or improve third-party models, except as permitted by Customer or required by law.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DonorDock
provenance_date: '2026-11-09'
provider_name: DonorDock
provider_slug: donordock
slug: donordock-ai-preferences
source_date: '2026-11-09'
source_filename: donordock-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.donordock.com/terms-conditions-privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DonorDock\naid: donordock\nurl: https://www.donordock.com/terms-conditions-privacy-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: DonorDock will not use Customer Content submitted to AI Services to train or improve third-party models,\n    except as permitted by Customer or required by law.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: DonorDock may process Customer Content through AI Services to deliver features such as natural-language\n    generation, data insights, and content suggestions.\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: conditional\n  text: Customer-Connected AI Tools can only access and act on data within the permissions of the DonorDock user\n    who authorized them.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.donordock.com/llms.txt\n  x-probed: https://donordock.com\n"
source_yaml_url: https://artifacts.apis.io/donordock/ai-preferences/donordock-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from DonorDock's own page on 2026-11-09.
synthetic: false
tags:
- Non-Profit
- Software-as-a-Service
- Fundraising
- Donor Management
- Artificial Intelligence
---
