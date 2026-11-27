---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automated means to access the Services.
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
    llms_txt_url: https://radicalhealth.ai/llms.txt
    x-probed: https://radicalhealth.ai
  train_ai:
    stance: allowed
    text: the development and commercialization of AI models, algorithms, tools, and related artificial intelligence products, which may include training artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Radical Health
provenance_date: '2026-11-10'
provider_name: Radical Health
provider_slug: radicalhealth
slug: radicalhealth-ai-preferences
source_date: '2026-11-10'
source_filename: radicalhealth-ai-preferences.yml
source_heading: AI Preferences
source_page: https://platform.radicalhealth.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Radical Health\naid: radicalhealth\nurl: https://platform.radicalhealth.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: the development and commercialization of AI models, algorithms, tools, and related artificial intelligence\n    products, which may include training artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automated means to access the Services.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://radicalhealth.ai/llms.txt\n  x-probed: https://radicalhealth.ai\n"
source_yaml_url: https://artifacts.apis.io/radicalhealth/ai-preferences/radicalhealth-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Radical Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Oncology
- Artificial Intelligence
- Clinical Trials
- Patient Care
- Digital Health
---
