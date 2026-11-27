---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Website for any purpose, including monitoring, scraping, data mining, data extraction, data harvesting, or copying any of the material on the Website.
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
    x-probed: https://www.nwmls.com
  train_ai:
    stance: prohibited
    text: Access or use the Website or any Third-Party Service Provider products or services to develop, train, improve, or commercialize a competing product, service, platform, model, database, or derivative work.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: NWMLS
provenance_date: '2026-11-10'
provider_name: NWMLS
provider_slug: nwmls
slug: nwmls-ai-preferences
source_date: '2026-11-10'
source_filename: nwmls-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nwmls.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NWMLS\naid: nwmls\nurl: https://www.nwmls.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Access or use the Website or any Third-Party Service Provider products or services to develop, train, improve,\n    or commercialize a competing product, service, platform, model, database, or derivative work.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Website\
  \ for any purpose,\n    including monitoring, scraping, data mining, data extraction, data harvesting, or copying any of the material\n    on the Website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nwmls.com\n"
source_yaml_url: https://artifacts.apis.io/nwmls/ai-preferences/nwmls-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from NWMLS's own page on 2026-11-10.
synthetic: false
tags:
- Company
---
