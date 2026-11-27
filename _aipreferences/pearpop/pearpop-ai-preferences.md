---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use a bot or other automatic process to harvest information or Content on Peari.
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
    x-probed: https://www.pearpop.com
  train_ai:
    stance: allowed
    text: We reserve the right to use your Content to train our models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: PearPop
provenance_date: '2026-11-10'
provider_name: PearPop
provider_slug: pearpop
slug: pearpop-ai-preferences
source_date: '2026-11-10'
source_filename: pearpop-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pearpop.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PearPop\naid: pearpop\nurl: https://pearpop.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: We reserve the right to use your Content to train our models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use a bot or other automatic process to harvest information or Content on Peari.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.pearpop.com\n"
source_yaml_url: https://artifacts.apis.io/pearpop/ai-preferences/pearpop-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from PearPop's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Creator Economy
- Influencer Marketing
- Social Media
- Marketing
- Marketplace
- Talent Management
- Artificial Intelligence
---
