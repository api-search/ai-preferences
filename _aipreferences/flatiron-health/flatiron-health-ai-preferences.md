---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Flatiron retains the right to block such technologies if excessive web traffic from the automated program/AI technology reaches a threshold that poses a risk to the stability of the operation of the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Use of AI and other automated programs are subject to the following conditions
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://flatiron.com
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
name: Flatiron Health
provenance_date: '2026-11-09'
provider_name: Flatiron Health
provider_slug: flatiron-health
slug: flatiron-health-ai-preferences
source_date: '2026-11-09'
source_filename: flatiron-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://flatironhealth.legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Flatiron Health\naid: flatiron-health\nurl: https://flatironhealth.legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Use of AI and other automated programs are subject to the following conditions\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Flatiron retains the right to block such technologies if excessive web traffic from the automated program/AI\n    technology reaches a threshold that poses a risk to the stability of the operation\
  \ of the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://flatiron.com\n"
source_yaml_url: https://artifacts.apis.io/flatiron-health/ai-preferences/flatiron-health-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Flatiron Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Oncology
- Real-World Data
- Real-World Evidence
- Clinical Trials
- Life Sciences
- Electronic Health Records
- Clinical Research
---
