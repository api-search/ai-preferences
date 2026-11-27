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
    stance: prohibited
    text: or submit Antares Data to a public or shared generative-AI service, without Antares’s prior written approval.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://antaresindustries.com
  train_ai:
    stance: prohibited
    text: Supplier shall not sell, monetize, mine, profile, or use Antares Data to train or improve any public, shared, or generalized artificial-intelligence or machine-learning model, or submit Antares Data to a public or shared generative-AI service, without Antares’s prior written approval.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Antares Nuclear
provenance_date: '2026-11-09'
provider_name: Antares Nuclear
provider_slug: antares-nuclear
slug: antares-nuclear-ai-preferences
source_date: '2026-11-09'
source_filename: antares-nuclear-ai-preferences.yml
source_heading: AI Preferences
source_page: https://antaresindustries.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Antares Nuclear\naid: antares-nuclear\nurl: https://antaresindustries.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Supplier shall not sell, monetize, mine, profile, or use Antares Data to train or improve any public, shared,\n    or generalized artificial-intelligence or machine-learning model, or submit Antares Data to a public or shared\n    generative-AI service, without Antares’s prior written approval.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: or submit Antares Data to a public or shared generative-AI\
  \ service, without Antares’s prior written approval.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://antaresindustries.com\n"
source_yaml_url: https://artifacts.apis.io/antares-nuclear/ai-preferences/antares-nuclear-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Antares Nuclear's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Nuclear
- Energy
- Microreactor
- Defense
---
