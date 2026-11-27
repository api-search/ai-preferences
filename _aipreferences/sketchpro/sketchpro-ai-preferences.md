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
    stance: conditional
    text: solely for the purpose of analyzing BIM and Revit project context, generating copilot responses, assisting with model queries and documentation workflows
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://sketchpro.ai
  train_ai:
    stance: prohibited
    text: Company shall not use Design Data or Project Standards for any purpose other than providing the Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sketchpro
provenance_date: '2026-11-10'
provider_name: Sketchpro
provider_slug: sketchpro
slug: sketchpro-ai-preferences
source_date: '2026-11-10'
source_filename: sketchpro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sketchpro.ai/copilot/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sketchpro\naid: sketchpro\nurl: https://sketchpro.ai/copilot/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Company shall not use Design Data or Project Standards for any purpose other than providing the Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: solely for the purpose of analyzing BIM and Revit project context, generating copilot responses, assisting\n    with model queries and documentation workflows\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sketchpro.ai\n"
source_yaml_url: https://artifacts.apis.io/sketchpro/ai-preferences/sketchpro-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Sketchpro's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Architecture
- Construction
- AEC
- Revit
- BIM
- Documentation
- Copilot
- Productivity
---
