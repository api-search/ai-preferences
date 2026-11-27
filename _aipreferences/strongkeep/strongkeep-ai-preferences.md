---
claim_count: 2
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
    stance: conditional
    text: AI may be used to generate content, analyze patterns, detect threats, and optimize the performance of our Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://strongkeep.com/llms.txt
    x-probed: https://strongkeep.com
  train_ai:
    stance: conditional
    text: StrongKeep may use and process your data, including User Content, for the purposes of training, testing, and refining our AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Strongkeep
provenance_date: '2026-11-10'
provider_name: Strongkeep
provider_slug: strongkeep
slug: strongkeep-ai-preferences
source_date: '2026-11-10'
source_filename: strongkeep-ai-preferences.yml
source_heading: AI Preferences
source_page: https://strongkeep.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Strongkeep\naid: strongkeep\nurl: https://strongkeep.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: StrongKeep may use and process your data, including User Content, for the purposes of training, testing,\n    and refining our AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI may be used to generate content, analyze patterns, detect threats, and optimize the performance of our\n    Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://strongkeep.com/llms.txt\n  x-probed: https://strongkeep.com\n"
source_yaml_url: https://artifacts.apis.io/strongkeep/ai-preferences/strongkeep-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Strongkeep's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cybersecurity
- Security
- Small Business
- Malware Protection
- Phishing
- Security Awareness Training
- Compliance
- Human Risk
- 500 Global
---
