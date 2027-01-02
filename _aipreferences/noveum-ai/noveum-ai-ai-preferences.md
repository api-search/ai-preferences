---
api_specs:
- filename: noveum-ai-openapi.yml
  format: yaml
  label: Noveum API
  slug: noveum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noveum-ai/openapi/noveum-ai-openapi.yml
claim_count: 3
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
    text: subprocessors (e.g., cloud hosting, model providers you configure) to process Customer Content on our behalf for the same purposes
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://noveum.ai/llms.txt
    x-probed: https://noveum.ai
  train_ai:
    stance: prohibited
    text: We do not use Customer Content to train or fine-tune AI or machine-learning models.
  train_genai:
    stance: prohibited
    text: We do not use Customer Content to train or fine-tune AI or machine-learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: noveum-ai
provenance_date: '2026-11-10'
provider_name: Noveum
provider_slug: noveum-ai
slug: noveum-ai-ai-preferences
source_date: '2026-11-10'
source_filename: noveum-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://noveum.ai/en/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: noveum-ai\naid: noveum-ai\nurl: https://noveum.ai/en/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Content to train or fine-tune AI or machine-learning models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use Customer Content to train or fine-tune AI or machine-learning models.\nai_use:\n  stance: conditional\n  text: subprocessors (e.g., cloud hosting, model providers you configure) to process Customer Content on our behalf\n    for the same purposes\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n\
  \  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://noveum.ai/llms.txt\n  x-probed: https://noveum.ai\n"
source_yaml_url: https://artifacts.apis.io/noveum-ai/ai-preferences/noveum-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from noveum-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Evaluation
- Observability
- Enterprise
---
