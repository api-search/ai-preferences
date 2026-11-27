---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use any robot, spider, site search/retrieval application, or other manual or automatic device or process to download, access, retrieve, index, "data mine", or in any way reproduce or circumvent, avoid, bypass, remove, or deactivate the navigational structure or technical measures or presentation of the Services or its contents;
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
    content_signals: true
    llms_txt_url: https://www.brightline.com/llms.txt
    x-probed: https://www.brightline.com
  train_ai:
    stance: prohibited
    text: You will not use any data contained in or obtained from the Services to train any large language models or other forms of generative artificial intelligence;
  train_genai:
    stance: prohibited
    text: You will not use any data contained in or obtained from the Services to train any large language models or other forms of generative artificial intelligence;
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Brightline
provenance_date: '2026-11-09'
provider_name: Brightline
provider_slug: brightline
slug: brightline-ai-preferences
source_date: '2026-11-09'
source_filename: brightline-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.brightline.com/policies-and-terms/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brightline\naid: brightline\nurl: https://www.brightline.com/policies-and-terms/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You will not use any data contained in or obtained from the Services to train any large language models\n    or other forms of generative artificial intelligence;\ntrain_genai:\n  stance: prohibited\n  text: You will not use any data contained in or obtained from the Services to train any large language models\n    or other forms of generative artificial intelligence;\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use any robot, spider, site search/retrieval application, or other manual or automatic device\n    or process to download, access, retrieve, index, \"data mine\", or in any way reproduce or circumvent, avoid,\n    bypass, remove, or deactivate the navigational structure or technical measures or presentation of the Services\n    or its contents;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.brightline.com/llms.txt\n  x-probed: https://www.brightline.com\n"
source_yaml_url: https://artifacts.apis.io/brightline/ai-preferences/brightline-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Brightline's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Life Sciences
- Health
- Mental Health
- Pediatrics
- Telehealth
- Behavioral Health
- Healthcare
---
