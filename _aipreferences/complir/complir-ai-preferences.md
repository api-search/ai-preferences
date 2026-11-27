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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.complir.io/llms.txt
    x-probed: https://www.complir.io
  train_ai:
    stance: conditional
    text: The Licensor may use anonymised and aggregated Input and Output for analytics, product improvement or research, provided such use does not identify the Licensee, its Users or any individual.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Complir
provenance_date: '2026-11-09'
provider_name: Complir
provider_slug: complir
slug: complir-ai-preferences
source_date: '2026-11-09'
source_filename: complir-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.complir.io/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Complir\naid: complir\nurl: https://www.complir.io/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The Licensor may use anonymised and aggregated Input and Output for analytics, product improvement or research,\n    provided such use does not identify the Licensee, its Users or any individual.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.complir.io/llms.txt\n  x-probed: https://www.complir.io\n"
source_yaml_url: https://artifacts.apis.io/complir/ai-preferences/complir-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Complir's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Compliance
- RegTech
- Product Compliance
- Retail
- Artificial Intelligence
- Sustainability
- ESG
---
