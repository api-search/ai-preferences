---
claim_count: 3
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
    stance: prohibited
    text: submit, upload, or otherwise input any Content or Click Confidential Information into, or allow any Content or Click Confidential Information to be processed by, any artificial intelligence or machine learning tools, algorithms, or models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.clicktherapeutics.com
  train_ai:
    stance: prohibited
    text: use any Content or Click Confidential Information to train or develop any artificial intelligence or machine learning tools, algorithms, or models
  train_genai:
    stance: prohibited
    text: use any Content or Click Confidential Information to train or develop any artificial intelligence or machine learning tools, algorithms, or models, or any foundation models or other large-scale models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Click Therapeutics
provenance_date: '2026-11-09'
provider_name: Click Therapeutics
provider_slug: click-therapeutics
slug: click-therapeutics-ai-preferences
source_date: '2026-11-09'
source_filename: click-therapeutics-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.clicktherapeutics.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Click Therapeutics\naid: click-therapeutics\nurl: https://www.clicktherapeutics.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use any Content or Click Confidential Information to train or develop any artificial intelligence or machine\n    learning tools, algorithms, or models\ntrain_genai:\n  stance: prohibited\n  text: use any Content or Click Confidential Information to train or develop any artificial intelligence or machine\n    learning tools, algorithms, or models, or any foundation models or other large-scale models\nai_use:\n  stance: prohibited\n  text: submit,\
  \ upload, or otherwise input any Content or Click Confidential Information into, or allow any Content\n    or Click Confidential Information to be processed by, any artificial intelligence or machine learning tools,\n    algorithms, or models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.clicktherapeutics.com\n"
source_yaml_url: https://artifacts.apis.io/click-therapeutics/ai-preferences/click-therapeutics-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Click Therapeutics's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Digital Therapeutics
- Prescription Digital Therapeutics
- Medical Devices
- Mental Health
- Life Sciences
- Software as a Medical Device
---
