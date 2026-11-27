---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access the Site through any automated or non-human means, whether through a bot, script, similar technology or otherwise, without written permission from us.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.outlier.org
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
name: Outlier
provenance_date: '2026-11-10'
provider_name: Outlier
provider_slug: outlier
slug: outlier-ai-preferences
source_date: '2026-11-10'
source_filename: outlier-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.outlier.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Outlier\naid: outlier\nurl: https://www.outlier.org/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Access the Site through any automated or non-human means, whether through a bot, script, similar technology\n    or otherwise, without written permission from us.\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent\
  \ or purchasing agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.outlier.org\n"
source_yaml_url: https://artifacts.apis.io/outlier/ai-preferences/outlier-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Outlier's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Education
- E-Learning
- Dual Enrollment
- E-Commerce
- Shopify
- Agentic Commerce
- MCP
---
