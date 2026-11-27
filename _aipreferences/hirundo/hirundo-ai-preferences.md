---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Create false personas, multiple identities, use bots or other automated software programs to defraud or which otherwise violate these Terms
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
    x-probed: https://hirundo.io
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
name: Hirundo
provenance_date: '2026-11-09'
provider_name: Hirundo
provider_slug: hirundo
slug: hirundo-ai-preferences
source_date: '2026-11-09'
source_filename: hirundo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hirundo.io/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hirundo\naid: hirundo\nurl: https://www.hirundo.io/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Create false personas, multiple identities, use bots or other automated software programs to defraud or\n    which otherwise violate these Terms\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://hirundo.io\n"
source_yaml_url: https://artifacts.apis.io/hirundo/ai-preferences/hirundo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Hirundo's own page on 2026-11-09.
synthetic: false
tags:
- Machine Unlearning
- AI Safety
- Model Security
- Privacy
---
