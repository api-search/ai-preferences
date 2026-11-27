---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Any person or entity who interacts with the Website directly or indirectly, including through automated technologies, web crawlers, bots, artificial intelligence systems, data mining tools, or similar technologies, is considered a user of the Website and is subject to these Terms & Conditions.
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
    llms_txt_url: https://generalfusion.com/llms.txt
    x-probed: https://generalfusion.com
  train_ai:
    stance: conditional
    text: Use automated scraping, data harvesting, web crawling, or any automated or systematic process, including for the purposes of developing, training, or improving artificial intelligence or machine learning models, without prior written consent from General Fusion.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: General Fusion
provenance_date: '2026-11-09'
provider_name: General Fusion
provider_slug: general-fusion
slug: general-fusion-ai-preferences
source_date: '2026-11-09'
source_filename: general-fusion-ai-preferences.yml
source_heading: AI Preferences
source_page: https://generalfusion.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: General Fusion\naid: general-fusion\nurl: https://generalfusion.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use automated scraping, data harvesting, web crawling, or any automated or systematic process, including\n    for the purposes of developing, training, or improving artificial intelligence or machine learning models, without\n    prior written consent from General Fusion.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n\
  \  text: Any person or entity who interacts with the Website directly or indirectly, including through automated\n    technologies, web crawlers, bots, artificial intelligence systems, data mining tools, or similar technologies,\n    is considered a user of the Website and is subject to these Terms & Conditions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://generalfusion.com/llms.txt\n  x-probed: https://generalfusion.com\n"
source_yaml_url: https://artifacts.apis.io/general-fusion/ai-preferences/general-fusion-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from General Fusion's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Fusion Energy
- Clean Energy
- Nuclear Fusion
- Deep Tech
- Research
- Canada
---
