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
    llms_txt_url: null
    x-probed: https://aveni.ai
  train_ai:
    stance: prohibited
    text: Any automated analytical technique aimed at analysing text and data in digital form to generate information or develop, train, fine-tune or validate AI systems or models which includes but is not limited to patterns, trends and correlations.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aveni
provenance_date: '2026-11-09'
provider_name: Aveni
provider_slug: aveni
slug: aveni-ai-preferences
source_date: '2026-11-09'
source_filename: aveni-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aveni.ai/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aveni\naid: aveni\nurl: https://aveni.ai/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Any automated analytical technique aimed at analysing text and data in digital form to generate information\n    or develop, train, fine-tune or validate AI systems or models which includes but is not limited to patterns,\n    trends and correlations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aveni.ai\n"
source_yaml_url: https://artifacts.apis.io/aveni/ai-preferences/aveni-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Aveni's own page on 2026-11-09.
synthetic: false
tags:
- Fintech
- RegTech
- Artificial Intelligence
- Financial Services
- Edinburgh
---
