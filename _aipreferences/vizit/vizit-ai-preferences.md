---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Services in an automated manner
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
    aipref_header: null
    content_signals: null
    llms_txt_url: https://www.vizit.com/llms.txt
    x-probed: https://www.vizit.com
  train_ai:
    stance: prohibited
    text: use any Output (including any Generated Image, Vizit Score, recommendation, or any portion thereof) to create, build, develop, train, test, validate, fine-tune, or otherwise improve any machine learning model, algorithm, artificial intelligence system, neural network, or automated decision-making system
  train_genai:
    stance: prohibited
    text: use any Output (including any Generated Image, Vizit Score, recommendation, or any portion thereof) to create, build, develop, train, test, validate, fine-tune, or otherwise improve any machine learning model, algorithm, artificial intelligence system, neural network, or automated decision-making system
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vizit
provenance_date: '2026-11-10'
provider_name: Vizit
provider_slug: vizit
slug: vizit-ai-preferences
source_date: '2026-11-10'
source_filename: vizit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vizit.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vizit\naid: vizit\nurl: https://www.vizit.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use any Output (including any Generated Image, Vizit Score, recommendation, or any portion thereof) to create,\n    build, develop, train, test, validate, fine-tune, or otherwise improve any machine learning model, algorithm,\n    artificial intelligence system, neural network, or automated decision-making system\ntrain_genai:\n  stance: prohibited\n  text: use any Output (including any Generated Image, Vizit Score, recommendation, or any portion thereof) to create,\n    build,\
  \ develop, train, test, validate, fine-tune, or otherwise improve any machine learning model, algorithm,\n    artificial intelligence system, neural network, or automated decision-making system\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Services in an automated manner\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://www.vizit.com/llms.txt\n  x-probed: https://www.vizit.com\n"
source_yaml_url: https://artifacts.apis.io/vizit/ai-preferences/vizit-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Vizit's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Visual AI
- E-Commerce
- Digital Shelf
- Image Analytics
- Content Effectiveness
- Retail Media
- Product Detail Pages
- Machine Learning
- Generative AI
---
