---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: or bypass our robot exclusion headers or any other measures we may use to prevent or restrict access to the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: our Providers and Coaches may use an artificial intelligence program to assist in generating medical documentation and supporting certain clinical workflows.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.joincalibrate.com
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
name: Calibrate
provenance_date: '2026-11-09'
provider_name: Calibrate
provider_slug: calibrate
slug: calibrate-ai-preferences
source_date: '2026-11-09'
source_filename: calibrate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.joincalibrate.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Calibrate\naid: calibrate\nurl: https://www.joincalibrate.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: our Providers and Coaches may use an artificial intelligence program to assist in generating medical documentation\n    and supporting certain clinical workflows.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: or bypass our robot exclusion headers or any other measures we may use to prevent or restrict access to\n    the\
  \ Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.joincalibrate.com\n"
source_yaml_url: https://artifacts.apis.io/calibrate/ai-preferences/calibrate-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Calibrate's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Telehealth
- Weight Loss
- Metabolic Health
- GLP-1
- Digital Health
---
