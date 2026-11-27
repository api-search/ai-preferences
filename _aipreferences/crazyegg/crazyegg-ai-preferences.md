---
claim_count: 3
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
    text: Crazy Egg may use artificial intelligence, machine learning, or similar technologies to provide certain features within the Services, such as automated insights, summaries, recommendations, or analytics.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.crazyegg.com/llms.txt
    x-probed: https://www.crazyegg.com
  train_ai:
    stance: prohibited
    text: For clarity, Client Data will not be used to train artificial intelligence or machine learning models.
  train_genai:
    stance: prohibited
    text: Client Data processed by artificial intelligence systems is used only to provide the Services to the applicable Client and is not used to develop, improve, fine-tune, or train generalized artificial intelligence or machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Crazy Egg
provenance_date: '2026-11-09'
provider_name: Crazy Egg
provider_slug: crazyegg
slug: crazyegg-ai-preferences
source_date: '2026-11-09'
source_filename: crazyegg-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.crazyegg.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Crazy Egg\naid: crazyegg\nurl: https://www.crazyegg.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: For clarity, Client Data will not be used to train artificial intelligence or machine learning models.\ntrain_genai:\n  stance: prohibited\n  text: Client Data processed by artificial intelligence systems is used only to provide the Services to the applicable\n    Client and is not used to develop, improve, fine-tune, or train generalized artificial intelligence or machine\n    learning models.\nai_use:\n  stance: allowed\n  text: Crazy Egg may use artificial\
  \ intelligence, machine learning, or similar technologies to provide certain\n    features within the Services, such as automated insights, summaries, recommendations, or analytics.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.crazyegg.com/llms.txt\n  x-probed: https://www.crazyegg.com\n"
source_yaml_url: https://artifacts.apis.io/crazyegg/ai-preferences/crazyegg-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Crazy Egg's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Analytics
- Heatmaps
- Session Recording
- A/B Testing
- Conversion Optimization
- GraphQL
- MCP
---
