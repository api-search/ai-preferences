---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not access or use the Website through automated or non-human means, whether through a bot, scraper, script or otherwise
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
    x-probed: https://mastreforest.com
  train_ai:
    stance: prohibited
    text: you will not access or use the Website or any content thereon to train any artificial intelligence tools or models, any machine learning models, large language models, or similar tools or models
  train_genai:
    stance: prohibited
    text: you will not access or use the Website or any content thereon to train any artificial intelligence tools or models, any machine learning models, large language models, or similar tools or models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mast Reforestation
provenance_date: '2026-11-10'
provider_name: Mast Reforestation
provider_slug: mast-reforestation
slug: mast-reforestation-ai-preferences
source_date: '2026-11-10'
source_filename: mast-reforestation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mastreforest.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mast Reforestation\naid: mast-reforestation\nurl: https://www.mastreforest.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: you will not access or use the Website or any content thereon to train any artificial intelligence tools\n    or models, any machine learning models, large language models, or similar tools or models\ntrain_genai:\n  stance: prohibited\n  text: you will not access or use the Website or any content thereon to train any artificial intelligence tools\n    or models, any machine learning models, large language models, or similar tools or models\n\
  ai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not access or use the Website through automated or non-human means, whether through a bot, scraper,\n    script or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mastreforest.com\n"
source_yaml_url: https://artifacts.apis.io/mast-reforestation/ai-preferences/mast-reforestation-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Mast Reforestation's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Reforestation
- Carbon Removal
- Forestry
- Climate
- Sustainability
- Nurseries
- Carbon Credits
---
