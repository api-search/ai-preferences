---
claim_count: 2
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
    text: YAZIO uses AI functions to personalize the user experience.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.yazio.com
  train_ai:
    stance: prohibited
    text: YAZIO ensures that the data transmitted to OpenAI via their API interface will not be used for training or to improve general language models of OpenAI.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: YAZIO
provenance_date: '2026-11-10'
provider_name: YAZIO
provider_slug: yazio
slug: yazio-ai-preferences
source_date: '2026-11-10'
source_filename: yazio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://help.yazio.com/hc/en-us/articles/203444951-Terms-of-Use-Privacy-Policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: YAZIO\naid: yazio\nurl: https://help.yazio.com/hc/en-us/articles/203444951-Terms-of-Use-Privacy-Policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: YAZIO ensures that the data transmitted to OpenAI via their API interface will not be used for training\n    or to improve general language models of OpenAI.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: YAZIO uses AI functions to personalize the user experience.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.yazio.com\n"
source_yaml_url: https://artifacts.apis.io/yazio/ai-preferences/yazio-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from YAZIO's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health
- Digital Health
- Nutrition
- Calorie Tracking
- Weight Management
- Intermittent Fasting
- Fitness
- Consumer Health
- Mobile App
- Germany
---
