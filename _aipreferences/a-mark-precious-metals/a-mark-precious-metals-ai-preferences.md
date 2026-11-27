---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated means to access or use the Services, including scripts, bots, robots, spiders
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
    llms_txt_url: null
    x-probed: https://www.amark.com
  train_ai:
    stance: prohibited
    text: Use any of the content of the Services in connection with developing or training any technology that uses artificial intelligence, machine learning, or a large language model.
  train_genai:
    stance: prohibited
    text: Use any of the content of the Services in connection with developing or training any technology that uses artificial intelligence, machine learning, or a large language model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: A-Mark Precious Metals
provenance_date: '2026-11-09'
provider_name: A-Mark Precious Metals
provider_slug: a-mark-precious-metals
slug: a-mark-precious-metals-ai-preferences
source_date: '2026-11-09'
source_filename: a-mark-precious-metals-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.amark.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: A-Mark Precious Metals\naid: a-mark-precious-metals\nurl: https://www.amark.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any of the content of the Services in connection with developing or training any technology that uses\n    artificial intelligence, machine learning, or a large language model.\ntrain_genai:\n  stance: prohibited\n  text: Use any of the content of the Services in connection with developing or training any technology that uses\n    artificial intelligence, machine learning, or a large language model.\nai_use:\n  stance: unstated\n  text: null\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated means to access or use the Services, including scripts, bots, robots, spiders\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.amark.com\n"
source_yaml_url: https://artifacts.apis.io/a-mark-precious-metals/ai-preferences/a-mark-precious-metals-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from A-Mark Precious Metals's own page on 2026-11-09.
synthetic: false
tags:
- Precious Metals
- Trading
- Wholesale
- Gold
- Silver
- Bullion
- Finance
---
