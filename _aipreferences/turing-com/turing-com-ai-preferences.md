---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: To scrape, harvest, or extract data from the Services without Turing's prior written authorization;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Certain features and functionality of the Services utilize generative artificial intelligence models, including models provided by third-party AI providers.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.turing.com/llms.txt
    x-probed: https://www.turing.com
  train_ai:
    stance: allowed
    text: develop, train, evaluate, and improve artificial intelligence and machine learning models, algorithms, and systems, including models used to provide, support, or improve the Services
  train_genai:
    stance: allowed
    text: Third-party AI providers may use the Input or Output to train and improve the artificial intelligence models used to provide the Services.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Turing
provenance_date: '2026-11-10'
provider_name: Turing
provider_slug: turing-com
slug: turing-com-ai-preferences
source_date: '2026-11-10'
source_filename: turing-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.turing.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Turing\naid: turing-com\nurl: https://www.turing.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: develop, train, evaluate, and improve artificial intelligence and machine learning models, algorithms, and\n    systems, including models used to provide, support, or improve the Services\ntrain_genai:\n  stance: allowed\n  text: Third-party AI providers may use the Input or Output to train and improve the artificial intelligence models\n    used to provide the Services.\nai_use:\n  stance: allowed\n  text: Certain features and functionality of the Services utilize generative\
  \ artificial intelligence models, including\n    models provided by third-party AI providers.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: To scrape, harvest, or extract data from the Services without Turing's prior written authorization;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.turing.com/llms.txt\n  x-probed: https://www.turing.com\n"
source_yaml_url: https://artifacts.apis.io/turing-com/ai-preferences/turing-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Turing's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Training Data
- Reinforcement Learning
- Talent Network
- Enterprise AI
- Machine Learning
---
