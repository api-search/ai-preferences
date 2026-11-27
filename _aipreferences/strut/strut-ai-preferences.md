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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://strut.so/llms.txt
    x-probed: https://strut.so
  train_ai:
    stance: prohibited
    text: we do not use your writing to train AI models.
  train_genai:
    stance: prohibited
    text: we do not use your writing to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Strut
provenance_date: '2026-11-10'
provider_name: Strut
provider_slug: strut
slug: strut-ai-preferences
source_date: '2026-11-10'
source_filename: strut-ai-preferences.yml
source_heading: AI Preferences
source_page: https://strut.so/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Strut\naid: strut\nurl: https://strut.so/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we do not use your writing to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: we do not use your writing to train AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://strut.so/llms.txt\n  x-probed: https://strut.so\n"
source_yaml_url: https://artifacts.apis.io/strut/ai-preferences/strut-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Strut's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Writing
- Workspace
- Notebooks
- Long-form
---
