---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any "robot", "bot", "spider", "scraper" or other automated device, program, tool, algorithm, code, process or methodology to access, obtain, copy, monitor or republish any portion of our Site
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
    x-probed: https://www.tiney.co
  train_ai:
    stance: prohibited
    text: You shall not use, and we do not consent to the use of, our Site, or any data published by, or contained in, or accessible via, our Site or Services for the purposes of developing, training, fine-tuning or validating any AI system or model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tiney
provenance_date: '2026-11-10'
provider_name: Tiney
provider_slug: tiney
slug: tiney-ai-preferences
source_date: '2026-11-10'
source_filename: tiney-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tiney.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tiney\naid: tiney\nurl: https://www.tiney.co/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not use, and we do not consent to the use of, our Site, or any data published by, or contained\n    in, or accessible via, our Site or Services for the purposes of developing, training, fine-tuning or validating\n    any AI system or model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Any \"robot\", \"bot\", \"spider\", \"scraper\" or\
  \ other automated device, program, tool, algorithm, code, process\n    or methodology to access, obtain, copy, monitor or republish any portion of our Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.tiney.co\n"
source_yaml_url: https://artifacts.apis.io/tiney/ai-preferences/tiney-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Tiney's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Future Of Work
- Childcare
- Early Years Education
- Childminder Agency
- Marketplace
- United Kingdom
---
