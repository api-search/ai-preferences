---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://www.zinier.com/llms.txt
    x-probed: https://www.zinier.com
  train_ai:
    stance: conditional
    text: Provider may use Customer’s Content and data that Customer provides to the Provider for the purpose of Provider’s internal research, testing and development of improvements or enhancements to the PaaS
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zinier
provenance_date: '2026-11-10'
provider_name: Zinier
provider_slug: zinier
slug: zinier-ai-preferences
source_date: '2026-11-10'
source_filename: zinier-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zinier.com/legal/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zinier\naid: zinier\nurl: https://www.zinier.com/legal/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Provider may use Customer’s Content and data that Customer provides to the Provider for the purpose of Provider’s\n    internal research, testing and development of improvements or enhancements to the PaaS\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.zinier.com/llms.txt\n  x-probed: https://www.zinier.com\n"
source_yaml_url: https://artifacts.apis.io/zinier/ai-preferences/zinier-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Zinier's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Field Service Management
- No-Code
- Workflow Automation
- Enterprise Software
---
