---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated means to access or use the Website, including scripts, bots, scrapers, data miners, or similar software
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
    x-probed: https://www.jettiresources.com
  train_ai:
    stance: allowed
    text: Messages will be recorded and may be used by us and our vendor for quality assurance, product improvement, and AI training.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Jetti Resources
provenance_date: '2026-11-09'
provider_name: Jetti Resources
provider_slug: jetti-resources
slug: jetti-resources-ai-preferences
source_date: '2026-11-09'
source_filename: jetti-resources-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.jettiresources.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jetti Resources\naid: jetti-resources\nurl: https://www.jettiresources.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Messages will be recorded and may be used by us and our vendor for quality assurance, product improvement,\n    and AI training.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated means to access or use the Website, including scripts, bots, scrapers, data miners, or\n    similar software\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.jettiresources.com\n"
source_yaml_url: https://artifacts.apis.io/jetti-resources/ai-preferences/jetti-resources-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Jetti Resources's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Mining
- Copper
- Critical Minerals
- Metals
- Hydrometallurgy
- Cleantech
- Energy Transition
- Sustainability
- Industrial Technology
---
