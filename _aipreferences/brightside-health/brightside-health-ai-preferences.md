---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: interfere with or disrupt the Services or servers or networks connected to the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Brightside, its affiliates, and its third-party providers may use artificial intelligence (AI) and other machine learning technologies for your treatment, payment, or healthcare operations
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.brightside.com/llms.txt
    x-probed: https://www.brightside.com
  train_ai:
    stance: conditional
    text: To improve the functionality and accuracy of its AI tools, Brightside may use your data in accordance with all applicable laws, including the Health Insurance Portability and Accountability Act.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Brightside Health
provenance_date: '2026-11-09'
provider_name: Brightside Health
provider_slug: brightside-health
slug: brightside-health-ai-preferences
source_date: '2026-11-09'
source_filename: brightside-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.brightside.com/tou/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brightside Health\naid: brightside-health\nurl: https://www.brightside.com/tou/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: To improve the functionality and accuracy of its AI tools, Brightside may use your data in accordance with\n    all applicable laws, including the Health Insurance Portability and Accountability Act.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Brightside, its affiliates, and its third-party providers may use artificial intelligence (AI) and other\n    machine learning technologies for your treatment, payment, or healthcare\
  \ operations\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: interfere with or disrupt the Services or servers or networks connected to the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.brightside.com/llms.txt\n  x-probed: https://www.brightside.com\n"
source_yaml_url: https://artifacts.apis.io/brightside-health/ai-preferences/brightside-health-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Brightside Health's own page on 2026-11-09.
synthetic: false
tags:
- Telehealth
- Mental Health
- Behavioral Health
- Psychiatry
- Therapy
- Digital Health
- Healthcare
- Medication Management
- Substance Use Disorder
- Suicide Prevention
- Health Plans
---
