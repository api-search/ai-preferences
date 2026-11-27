---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: introducing malware, automated bots, or other disruptive code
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
    llms_txt_url: https://www.inventoryquant.com/llms.txt
    x-probed: https://www.inventoryquant.com
  train_ai:
    stance: allowed
    text: the User Data you submit may be utilized to train proprietary algorithms, including supervised and unsupervised learning systems, neural networks, and large language models
  train_genai:
    stance: allowed
    text: the User Data you submit may be utilized to train proprietary algorithms, including supervised and unsupervised learning systems, neural networks, and large language models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: InventoryQuant
provenance_date: '2026-11-09'
provider_name: InventoryQuant
provider_slug: inventoryquant
slug: inventoryquant-ai-preferences
source_date: '2026-11-09'
source_filename: inventoryquant-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.inventoryquant.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: InventoryQuant\naid: inventoryquant\nurl: https://www.inventoryquant.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: the User Data you submit may be utilized to train proprietary algorithms, including supervised and unsupervised\n    learning systems, neural networks, and large language models\ntrain_genai:\n  stance: allowed\n  text: the User Data you submit may be utilized to train proprietary algorithms, including supervised and unsupervised\n    learning systems, neural networks, and large language models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: introducing malware, automated bots, or other disruptive code\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.inventoryquant.com/llms.txt\n  x-probed: https://www.inventoryquant.com\n"
source_yaml_url: https://artifacts.apis.io/inventoryquant/ai-preferences/inventoryquant-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from InventoryQuant's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Insurance Technology
- Claims
- Inventory
- Contents Processing
- Public Adjusters
- Restoration
- Artificial Intelligence
- Transcription
- Y Combinator
---
