---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any "robot", "bot", "spider", "scraper" or other automated device, program, tool, algorithm, code, process or methodology to access, obtain, copy, monitor or republish any portion of the site, platform or any data, content, information or services accessed via the same.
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
    x-probed: https://polaron.ai
  train_ai:
    stance: prohibited
    text: You shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation to our site, our platform or any services provided via, or in relation to, our site or our platform.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Polaron
provenance_date: '2026-11-10'
provider_name: Polaron
provider_slug: polaron
slug: polaron-ai-preferences
source_date: '2026-11-10'
source_filename: polaron-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.polaron.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Polaron\naid: polaron\nurl: https://www.polaron.ai/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation\n    to our site, our platform or any services provided via, or in relation to, our site or our platform.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Any \"robot\", \"bot\", \"spider\", \"scraper\" or other automated device, program,\
  \ tool, algorithm, code, process\n    or methodology to access, obtain, copy, monitor or republish any portion of the site, platform or any data,\n    content, information or services accessed via the same.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://polaron.ai\n"
source_yaml_url: https://artifacts.apis.io/polaron/ai-preferences/polaron-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Polaron's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Materials Science
- Artificial Intelligence
- Machine Learning
- Microscopy
- Microstructure
- Batteries
- 3D Printing
- Deep Tech
- Simulation
---
