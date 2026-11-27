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
    content_signals: true
    llms_txt_url: https://fibr.ai/llms.txt
    x-probed: https://fibr.ai
  train_ai:
    stance: conditional
    text: The Service Provider may also use aggregated, anonymized, or de-identified data derived from Licensee Data to improve and develop its products and services, provided such data does not identify the Licensee or any individual.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fibr
provenance_date: '2026-11-09'
provider_name: Fibr
provider_slug: fibr
slug: fibr-ai-preferences
source_date: '2026-11-09'
source_filename: fibr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fibr.ai/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fibr\naid: fibr\nurl: https://fibr.ai/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The Service Provider may also use aggregated, anonymized, or de-identified data derived from Licensee Data\n    to improve and develop its products and services, provided such data does not identify the Licensee or any individual.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://fibr.ai/llms.txt\n  x-probed: https://fibr.ai\n"
source_yaml_url: https://artifacts.apis.io/fibr/ai-preferences/fibr-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Fibr's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Conversion Rate Optimization
- Personalization
- Landing Pages
- A/B Testing
- Experimentation
- Marketing
- Artificial Intelligence
- Agentic Web
- Web Experience
---
