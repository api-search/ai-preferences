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
    llms_txt_url: null
    x-probed: https://www.aidaly.com
  train_ai:
    stance: prohibited
    text: use the Services or their outputs to train, calibrate, or validate, in whole or in part any other systems, programs or platforms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aidaly
provenance_date: '2026-11-09'
provider_name: Aidaly
provider_slug: aidaly
slug: aidaly-ai-preferences
source_date: '2026-11-09'
source_filename: aidaly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aidaly.com/service-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aidaly\naid: aidaly\nurl: https://aidaly.com/service-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services or their outputs to train, calibrate, or validate, in whole or in part any other systems,\n    programs or platforms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://www.aidaly.com\n"
source_yaml_url: https://artifacts.apis.io/aidaly/ai-preferences/aidaly-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Aidaly's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Home Care
- Caregiving
- Medicaid
- Health Tech
- Digital Health
- Benefits
- Workforce
- United States
- Company
---
