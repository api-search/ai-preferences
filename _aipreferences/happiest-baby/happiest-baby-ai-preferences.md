---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use robots, spiders, scripts, service, software or any manual or automatic device, tool, or process designed to data mine or scrape the Content, data or information from the Services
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
    x-probed: https://www.happiestbaby.com
  train_ai:
    stance: prohibited
    text: 'Non-commercial use of the Content excludes the use of Content without prior written consent from HBI in connection with: (1) the development of any software program, including, but not limited to, training a machine learning or artificial intelligence (AI) system'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Happiest Baby
provenance_date: '2026-11-09'
provider_name: Happiest Baby
provider_slug: happiest-baby
slug: happiest-baby-ai-preferences
source_date: '2026-11-09'
source_filename: happiest-baby-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.happiestbaby.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Happiest Baby\naid: happiest-baby\nurl: https://legal.happiestbaby.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: 'Non-commercial use of the Content excludes the use of Content without prior written consent from HBI in\n    connection with: (1) the development of any software program, including, but not limited to, training a machine\n    learning or artificial intelligence (AI) system'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: Use robots, spiders, scripts, service, software or any manual or automatic device, tool, or process designed\n    to data mine or scrape the Content, data or information from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.happiestbaby.com\n"
source_yaml_url: https://artifacts.apis.io/happiest-baby/ai-preferences/happiest-baby-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Happiest Baby's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Baby
- Sleep Technology
- Smart Home
- IoT
- Health
- Hardware
---
