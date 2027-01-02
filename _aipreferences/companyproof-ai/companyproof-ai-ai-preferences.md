---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Only connect an AI agent or third-party integration you are authorised to use.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: including authorised internal API and agent workflows.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://companyproof.ai/llms.txt
    x-probed: https://companyproof.ai
  train_ai:
    stance: conditional
    text: Resale, onward distribution, customer-facing data delivery, bulk licensing, white-labelling and model-training rights require an express written grant.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: companyproof-ai
provenance_date: '2026-11-09'
provider_name: companyproof-ai
provider_slug: companyproof-ai
slug: companyproof-ai-ai-preferences
source_date: '2026-11-09'
source_filename: companyproof-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://companyproof.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: companyproof-ai\naid: companyproof-ai\nurl: https://companyproof.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Resale, onward distribution, customer-facing data delivery, bulk licensing, white-labelling and model-training\n    rights require an express written grant.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: including authorised internal API and agent workflows.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Only connect an AI agent or third-party integration you are authorised\
  \ to use.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://companyproof.ai/llms.txt\n  x-probed: https://companyproof.ai\n"
source_yaml_url: https://artifacts.apis.io/companyproof-ai/ai-preferences/companyproof-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from companyproof-ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Verification
- Compliance
- Data
- Company Proof
---
