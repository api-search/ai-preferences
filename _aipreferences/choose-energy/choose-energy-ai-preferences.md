---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, deep link, or other similar automated data gathering or extraction tools, program, algorithm, or methodology to “scrape”, access, acquire, copy, or monitor our Services or any portion of our Services or for any other purpose, without our prior written permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: This includes any use of the Content for training, adjustments, or grounding any machine learning or AI system, including as part of retrieval-augmented generation.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.chooseenergy.com
  train_ai:
    stance: prohibited
    text: nor use the Services for the development of any software algorithm, program, machine learning model, neural network, artificial intelligence or generative artificial intelligence (AI) tool, including, but not limited to, training or using the Services in connection with the development or operation of a machine learning or AI system.
  train_genai:
    stance: prohibited
    text: nor use the Services for the development of any software algorithm, program, machine learning model, neural network, artificial intelligence or generative artificial intelligence (AI) tool
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Choose Energy
provenance_date: '2026-11-09'
provider_name: Choose Energy
provider_slug: choose-energy
slug: choose-energy-ai-preferences
source_date: '2026-11-09'
source_filename: choose-energy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chooseenergy.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Choose Energy\naid: choose-energy\nurl: https://www.chooseenergy.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: nor use the Services for the development of any software algorithm, program, machine learning model, neural\n    network, artificial intelligence or generative artificial intelligence (AI) tool, including, but not limited\n    to, training or using the Services in connection with the development or operation of a machine learning or\n    AI system.\ntrain_genai:\n  stance: prohibited\n  text: nor use the Services for the development of any software algorithm,\
  \ program, machine learning model, neural\n    network, artificial intelligence or generative artificial intelligence (AI) tool\nai_use:\n  stance: prohibited\n  text: This includes any use of the Content for training, adjustments, or grounding any machine learning or AI\n    system, including as part of retrieval-augmented generation.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, deep link, or other similar automated data gathering or extraction tools,\n    program, algorithm, or methodology to “scrape”, access, acquire, copy, or monitor our Services or any portion\n    of our Services or for any other purpose, without our prior written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.chooseenergy.com\n"
source_yaml_url: https://artifacts.apis.io/choose-energy/ai-preferences/choose-energy-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Choose Energy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Energy
- Electricity
- Natural Gas
- Marketplace
- Utilities
- Comparison
- Deregulated Energy
- Solar
---
