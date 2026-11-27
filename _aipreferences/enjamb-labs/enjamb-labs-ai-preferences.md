---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When an agent reaches a Connected System it does so as that User and inside the permissions that User already holds.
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
    llms_txt_url: https://www.enjamb.ai/llms.txt
    x-probed: https://www.enjamb.ai
  train_ai:
    stance: prohibited
    text: We do not train, fine-tune, or evaluate models on your Customer Data, and our agreements with model providers prohibit them from doing so with data we send on your behalf.
  train_genai:
    stance: prohibited
    text: We do not train, fine-tune, or evaluate models on your Customer Data, and our agreements with model providers prohibit them from doing so with data we send on your behalf.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Enjamb Labs
provenance_date: '2026-11-09'
provider_name: Enjamb Labs
provider_slug: enjamb-labs
slug: enjamb-labs-ai-preferences
source_date: '2026-11-09'
source_filename: enjamb-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.enjamb.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Enjamb Labs\naid: enjamb-labs\nurl: https://www.enjamb.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train, fine-tune, or evaluate models on your Customer Data, and our agreements with model providers\n    prohibit them from doing so with data we send on your behalf.\ntrain_genai:\n  stance: prohibited\n  text: We do not train, fine-tune, or evaluate models on your Customer Data, and our agreements with model providers\n    prohibit them from doing so with data we send on your behalf.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: conditional\n  text: When an agent reaches a Connected System it does so as that User and inside the permissions that User already\n    holds.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.enjamb.ai/llms.txt\n  x-probed: https://www.enjamb.ai\n"
source_yaml_url: https://artifacts.apis.io/enjamb-labs/ai-preferences/enjamb-labs-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Enjamb Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Pharmaceuticals
- Drug Development
- Clinical Research
- Regulatory
- Life Sciences
---
