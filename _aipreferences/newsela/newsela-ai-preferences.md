---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, other automatic device, or manual process to “screen scrape,” monitor, “mine,” or copy the Newsela Content on the Newsela Platform;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: By accessing, using or otherwise interacting with any AI Tools, you agree to the implementation of such AI Tools as part of the Newsela Services provided to you via the Newsela Platform.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: https://newsela.com/llms.txt
    x-probed: https://newsela.com
  train_ai:
    stance: prohibited
    text: you agree that you shall not, and shall not permit any third party to, use the AI Tools or any AI Output to infringe third party rights, develop, train or improve any machine learning or other artificial intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Newsela
provenance_date: '2026-11-10'
provider_name: Newsela
provider_slug: newsela
slug: newsela-ai-preferences
source_date: '2026-11-10'
source_filename: newsela-ai-preferences.yml
source_heading: AI Preferences
source_page: https://solutions.newsela.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Newsela\naid: newsela\nurl: https://solutions.newsela.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: you agree that you shall not, and shall not permit any third party to, use the AI Tools or any AI Output\n    to infringe third party rights, develop, train or improve any machine learning or other artificial intelligence\n    models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: By accessing, using or otherwise interacting with any AI Tools, you agree to the implementation of such\n    AI Tools as part of the Newsela Services provided\
  \ to you via the Newsela Platform.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, other automatic device, or manual process to “screen scrape,” monitor, “mine,” or\n    copy the Newsela Content on the Newsela Platform;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://newsela.com/llms.txt\n  x-probed: https://newsela.com\n"
source_yaml_url: https://artifacts.apis.io/newsela/ai-preferences/newsela-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Newsela's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Education
- EdTech
- K-12
- Content
- Assessment
- Literacy
- Reading
- OneRoster
- LTI
---
