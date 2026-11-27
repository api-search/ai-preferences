---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl, harvest, mine, or extract data from the Services except as permitted by a public API on its stated terms or by applicable law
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
    x-probed: https://gensyn.ai
  train_ai:
    stance: allowed
    text: Gensyn may use Usage Data in aggregated or de-identified form to maintain, improve, secure, train, fine-tune, develop, and enhance Gensyn's current and future products, services, and technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gensyn
provenance_date: '2026-11-09'
provider_name: Gensyn
provider_slug: gensyn
slug: gensyn-ai-preferences
source_date: '2026-11-09'
source_filename: gensyn-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gensyn.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gensyn\naid: gensyn\nurl: https://www.gensyn.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Gensyn may use Usage Data in aggregated or de-identified form to maintain, improve, secure, train, fine-tune,\n    develop, and enhance Gensyn's current and future products, services, and technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl, harvest, mine, or extract data from the Services except as permitted by a public\
  \ API on its\n    stated terms or by applicable law\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://gensyn.ai\n"
source_yaml_url: https://artifacts.apis.io/gensyn/ai-preferences/gensyn-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Gensyn's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Decentralized Compute
- Blockchain
- Prediction Markets
- Agents
- Web3
---
