---
claim_count: 1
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
    stance: conditional
    text: MagicSchool may share Input with the AI Tools for this purpose and such AI Tools may not be required to maintain the confidentiality of any of Your Content.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.magicschool.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MagicSchool
provenance_date: '2026-11-10'
provider_name: MagicSchool
provider_slug: magicschool
slug: magicschool-ai-preferences
source_date: '2026-11-10'
source_filename: magicschool-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.magicschool.ai/privacy-security/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MagicSchool\naid: magicschool\nurl: https://www.magicschool.ai/privacy-security/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: MagicSchool may share Input with the AI Tools for this purpose and such AI Tools may not be required to\n    maintain the confidentiality of any of Your Content.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.magicschool.ai\n"
source_yaml_url: https://artifacts.apis.io/magicschool/ai-preferences/magicschool-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from MagicSchool's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Ai Apps
- Education
- EdTech
- Artificial Intelligence
- K-12
- Teachers
- Learning
---
