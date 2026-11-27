---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or attempt to use any engine, software, tool, agent or other device or mechanism (including without limitation any type of spider, web crawler or robot) to navigate, search, and/or extract information from the Services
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
    x-probed: https://www.aldi.us
  train_ai:
    stance: prohibited
    text: The foregoing prohibition expressly includes, without limitation using any portion of the Service Content to train or otherwise include in large language models, artificial intelligence technologies, or other machine learning tools, products, services, or features.
  train_genai:
    stance: prohibited
    text: using any portion of the Service Content to train or otherwise include in large language models, artificial intelligence technologies, or other machine learning tools, products, services, or features.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aldiusa
provenance_date: '2026-11-09'
provider_name: Aldiusa
provider_slug: aldiusa
slug: aldiusa-ai-preferences
source_date: '2026-11-09'
source_filename: aldiusa-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aldi.us/store/aldi/pages/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aldiusa\naid: aldiusa\nurl: https://www.aldi.us/store/aldi/pages/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: The foregoing prohibition expressly includes, without limitation using any portion of the Service Content\n    to train or otherwise include in large language models, artificial intelligence technologies, or other machine\n    learning tools, products, services, or features.\ntrain_genai:\n  stance: prohibited\n  text: using any portion of the Service Content to train or otherwise include in large language models, artificial\n    intelligence\
  \ technologies, or other machine learning tools, products, services, or features.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or attempt to use any engine, software, tool, agent or other device or mechanism (including without\n    limitation any type of spider, web crawler or robot) to navigate, search, and/or extract information from the\n    Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.aldi.us\n"
source_yaml_url: https://artifacts.apis.io/aldiusa/ai-preferences/aldiusa-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Aldiusa's own page on 2026-11-09.
synthetic: false
tags:
- Grocery
- Retail
- E-Commerce
- Low‑price
- Sustainability
---
