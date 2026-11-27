---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Abuse or excessively frequent requests to the Service via the API may result in the temporary or permanent suspension of your account’s access to the API.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Images sent only for inference (recognition, similarity, detection, …) are processed in memory to return the result and are not stored.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.ximilar.com/llms.txt
    x-probed: https://www.ximilar.com
  train_ai:
    stance: conditional
    text: Ximilar does not use the user’s Content to train, fine-tune, or evaluate any model offered to other customers or third parties, unless the user gives explicit written permission for a specific purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ximilar
provenance_date: '2026-11-10'
provider_name: Ximilar
provider_slug: ximilar
slug: ximilar-ai-preferences
source_date: '2026-11-10'
source_filename: ximilar-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ximilar.com/terms-of-use-privacy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ximilar\naid: ximilar\nurl: https://www.ximilar.com/terms-of-use-privacy/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Ximilar does not use the user’s Content to train, fine-tune, or evaluate any model offered to other customers\n    or third parties, unless the user gives explicit written permission for a specific purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Images sent only for inference (recognition, similarity, detection, …) are processed in memory to return\n    the result and are not stored.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: conditional\n  text: Abuse or excessively frequent requests to the Service via the API may result in the temporary or permanent\n    suspension of your account’s access to the API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.ximilar.com/llms.txt\n  x-probed: https://www.ximilar.com\n"
source_yaml_url: https://artifacts.apis.io/ximilar/ai-preferences/ximilar-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Ximilar's own page on 2026-11-10.
synthetic: false
tags:
- Computer Vision
- Image Recognition
- Visual Search
- Image Tagging
- Machine Learning
- Artificial Intelligence
- OCR
- Collectibles
- Fashion
- E-Commerce
- MCP
- Image Processing
---
