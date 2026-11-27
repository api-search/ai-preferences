---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any data mining, robots or similar data gathering or extraction methods
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Certain features of Crayon’s Services may incorporate or use certain large language models or other generative AI tools (“AI Tools”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.crayon.co
  train_ai:
    stance: prohibited
    text: Neither Crayon nor its AI Tools providers will use Customer data, User Content, Inputs, or Outputs to train, fine-tune, or otherwise improve any general-purpose AI or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Crayon
provenance_date: '2026-11-09'
provider_name: Crayon
provider_slug: crayon
slug: crayon-ai-preferences
source_date: '2026-11-09'
source_filename: crayon-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.crayon.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Crayon\naid: crayon\nurl: https://www.crayon.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Neither Crayon nor its AI Tools providers will use Customer data, User Content, Inputs, or Outputs to train,\n    fine-tune, or otherwise improve any general-purpose AI or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Certain features of Crayon’s Services may incorporate or use certain large language models or other generative\n    AI tools (“AI Tools”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: Use any data mining, robots or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.crayon.co\n"
source_yaml_url: https://artifacts.apis.io/crayon/ai-preferences/crayon-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Crayon's own page on 2026-11-09.
synthetic: false
tags:
- Competitive Intelligence
- Market Intelligence
- Sales Enablement
- Battlecards
- Win-Loss Analysis
- Product Marketing
- Artificial Intelligence
- MCP
---
