---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: The Services use AI models to analyse content and produce drafts, ideas, summaries and recommendations.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://adologyai.com/llms.txt
    x-probed: https://adologyai.com
  train_ai:
    stance: prohibited
    text: We do not use your data, including data from your connected advertising and social accounts, to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Adology
provenance_date: '2026-11-09'
provider_name: Adology
provider_slug: adologyai-com
slug: adologyai-com-ai-preferences
source_date: '2026-11-09'
source_filename: adologyai-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://adologyai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Adology\naid: adologyai-com\nurl: https://adologyai.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your data, including data from your connected advertising and social accounts, to train AI\n    models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: The Services use AI models to analyse content and produce drafts, ideas, summaries and recommendations.\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will\
  \ not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://adologyai.com/llms.txt\n  x-probed: https://adologyai.com\n"
source_yaml_url: https://artifacts.apis.io/adologyai-com/ai-preferences/adologyai-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Adology's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketing
- Intelligence
- Creative
- Analytics
---
