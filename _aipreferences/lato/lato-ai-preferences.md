---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means (bots, scrapers) to access the Service beyond its intended interface.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service processes user prompts and spreadsheet data through AI to generate responses and perform actions within Excel.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.latolabs.io
  train_ai:
    stance: prohibited
    text: Your data is never used to train AI models.
  train_genai:
    stance: prohibited
    text: Your data is never used to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lato
provenance_date: '2026-11-09'
provider_name: Lato
provider_slug: lato
slug: lato-ai-preferences
source_date: '2026-11-09'
source_filename: lato-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.latolabs.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lato\naid: lato\nurl: https://www.latolabs.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Your data is never used to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: Your data is never used to train AI models.\nai_use:\n  stance: allowed\n  text: The Service processes user prompts and spreadsheet data through AI to generate responses and perform actions\n    within Excel.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means (bots, scrapers) to access the Service beyond its intended interface.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.latolabs.io\n"
source_yaml_url: https://artifacts.apis.io/lato/ai-preferences/lato-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Lato's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Agents
- Market Research
- Due Diligence
- Investment
- Venture Capital
- Private Equity
- Simulation
- Voice
---
