---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through use of manual or automated means);
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The AI Services may include certain functionalities that are made available through the integration of any deep learning, and other artificial intelligence systems provided by third-party AI providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.bonfy.ai
  train_ai:
    stance: prohibited
    text: Your Client Data will not be used to train AI Services (as defined below) used by third parties or other Bonfy clients; Bonfy may use your Client Data to customize AI Services specific to you for the sole purpose of providing you the Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bonfy.AI
provenance_date: '2026-11-09'
provider_name: Bonfy.AI
provider_slug: bonfy-ai
slug: bonfy-ai-ai-preferences
source_date: '2026-11-09'
source_filename: bonfy-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bonfy.ai/terms-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bonfy.AI\naid: bonfy-ai\nurl: https://www.bonfy.ai/terms-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Your Client Data will not be used to train AI Services (as defined below) used by third parties or other\n    Bonfy clients; Bonfy may use your Client Data to customize AI Services specific to you for the sole purpose\n    of providing you the Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The AI Services may include certain functionalities that are made available through the integration of any\n    deep learning, and other artificial\
  \ intelligence systems provided by third-party AI providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through\n    use of manual or automated means);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bonfy.ai\n"
source_yaml_url: https://artifacts.apis.io/bonfy-ai/ai-preferences/bonfy-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Bonfy.AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Security
- Artificial Intelligence
- Enterprise
- Compliance
---
