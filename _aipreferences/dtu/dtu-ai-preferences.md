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
    stance: allowed
    text: The answer is yes, as long as students clearly indicate when and how they are utilizing AI.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.dtu.dk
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
name: Technical University of Denmark
provenance_date: '2026-11-09'
provider_name: Technical University of Denmark
provider_slug: dtu
slug: dtu-ai-preferences
source_date: '2026-11-09'
source_filename: dtu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ai.dtu.dk/rules/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Technical University of Denmark\naid: dtu\nurl: https://www.ai.dtu.dk/rules/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The answer is yes, as long as students clearly indicate when and how they are utilizing AI.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.dtu.dk\n"
source_yaml_url: https://artifacts.apis.io/dtu/ai-preferences/dtu-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Technical University of Denmark's own page on 2026-11-09.
synthetic: false
tags:
- Education
- Higher Education
- University
- Technical University
- Denmark
- Europe
- Identity Federation
- Research Data
- Library
- Course Catalog
- Wind Energy
---
