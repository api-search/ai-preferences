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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://open.fda.gov
  train_ai:
    stance: conditional
    text: or for AI training purposes, must first obtain an appropriate license from The GMDN Agency.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: openFDA
provenance_date: '2026-11-10'
provider_name: openFDA
provider_slug: open-fda
slug: open-fda-ai-preferences
source_date: '2026-11-10'
source_filename: open-fda-ai-preferences.yml
source_heading: AI Preferences
source_page: https://open.fda.gov/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: openFDA\naid: open-fda\nurl: https://open.fda.gov/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: or for AI training purposes, must first obtain an appropriate license from The GMDN Agency.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://open.fda.gov\n"
source_yaml_url: https://artifacts.apis.io/open-fda/ai-preferences/open-fda-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from openFDA's own page on 2026-11-10.
synthetic: false
tags:
- FDA
- Food and Drug Administration
- Drug Safety
- Adverse Events
- Drug Labels
- Recalls
- Medical Devices
- Food Safety
- Tobacco
- Public Health
- Open Data
- Government
- Regulatory
- FAERS
- SPL
---
