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
    stance: allowed
    text: Guidewheel may utilize artificial intelligence technology (“AI Technology”), where Customer Data may be processed by such AI Technology to provide or supplement analyses
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.guidewheel.com/llms.txt
    x-probed: https://www.guidewheel.com
  train_ai:
    stance: conditional
    text: Customer Data will not be used to train, develop or improve any AI Technology.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Guidewheel
provenance_date: '2026-11-09'
provider_name: Guidewheel
provider_slug: guidewheel
slug: guidewheel-ai-preferences
source_date: '2026-11-09'
source_filename: guidewheel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.guidewheel.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Guidewheel\naid: guidewheel\nurl: https://www.guidewheel.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer Data will not be used to train, develop or improve any AI Technology.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Guidewheel may utilize artificial intelligence technology (“AI Technology”), where Customer Data may be\n    processed by such AI Technology to provide or supplement analyses\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.guidewheel.com/llms.txt\n  x-probed: https://www.guidewheel.com\n"
source_yaml_url: https://artifacts.apis.io/guidewheel/ai-preferences/guidewheel-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Guidewheel's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Manufacturing
- Industrial IoT
- Machine Monitoring
- OEE
- Factory Ops
- Predictive Maintenance
- Energy
- Sensors
- Telemetry
---
