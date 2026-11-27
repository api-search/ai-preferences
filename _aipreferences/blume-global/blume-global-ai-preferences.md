---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider or other automatic device, process or means to access the Blume Platform or Services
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
    x-probed: https://www.blumeglobal.com
  train_ai:
    stance: allowed
    text: Blume Global may use Statistics for any purpose (including to improve machine learning and artificial intelligence technologies used in connection with the Blume Platform and Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Blume Global
provenance_date: '2026-11-09'
provider_name: Blume Global
provider_slug: blume-global
slug: blume-global-ai-preferences
source_date: '2026-11-09'
source_filename: blume-global-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.blumeglobal.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Blume Global\naid: blume-global\nurl: https://www.blumeglobal.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Blume Global may use Statistics for any purpose (including to improve machine learning and artificial intelligence\n    technologies used in connection with the Blume Platform and Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider or other automatic device, process or means to access the Blume Platform\
  \ or Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.blumeglobal.com\n"
source_yaml_url: https://artifacts.apis.io/blume-global/ai-preferences/blume-global-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Blume Global's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Supply Chain
- Logistics
- Software-as-a-Service
- Visibility
---
