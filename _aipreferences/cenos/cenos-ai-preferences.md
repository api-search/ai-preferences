---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: The use of automated scripts in order to collect information or to interact with CENOS Software in other similar ways, unless the scripts are provided by CENOS and/or their use is authorized by CENOS.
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
    x-probed: https://cenos-platform.com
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
name: Cenos
provenance_date: '2026-11-09'
provider_name: Cenos
provider_slug: cenos
slug: cenos-ai-preferences
source_date: '2026-11-09'
source_filename: cenos-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cenos-platform.com/about/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cenos\naid: cenos\nurl: https://cenos-platform.com/about/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: The use of automated scripts in order to collect information or to interact with CENOS Software in other\n    similar ways, unless the scripts are provided by CENOS and/or their use is authorized by CENOS.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://cenos-platform.com\n"
source_yaml_url: https://artifacts.apis.io/cenos/ai-preferences/cenos-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cenos's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Simulation
- Engineering
- Electromagnetics
- Induction Heating
- Radio Frequency
- Wireless Charging
- CAE
- FEM
---
