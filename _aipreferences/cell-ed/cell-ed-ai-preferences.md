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
    stance: allowed
    text: Our Service may utilize AI technologies to enhance experiences and improve offerings.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.cell-ed.com
  train_ai:
    stance: conditional
    text: Data use for AI model training
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cell-Ed
provenance_date: '2026-11-09'
provider_name: Cell-Ed
provider_slug: cell-ed
slug: cell-ed-ai-preferences
source_date: '2026-11-09'
source_filename: cell-ed-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cell-ed.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cell-Ed\naid: cell-ed\nurl: https://www.cell-ed.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Data use for AI model training\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our Service may utilize AI technologies to enhance experiences and improve offerings.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cell-ed.com\n"
source_yaml_url: https://artifacts.apis.io/cell-ed/ai-preferences/cell-ed-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Cell-Ed's own page on 2026-11-09.
synthetic: false
tags:
- Education
- Mobile Learning
- Workforce Development
- Microlearning
- Skill Building
- Company
---
