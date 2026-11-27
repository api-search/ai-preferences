---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Unauthorized attempts to upload, extract, or otherwise scrape Contents
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: upload or otherwise rely on Contents as training data or other use in connection with artificial intelligence
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.fanniemae.com
  train_ai:
    stance: prohibited
    text: upload or otherwise rely on Contents as training data or other use in connection with artificial intelligence
  train_genai:
    stance: prohibited
    text: modeling applications, including Generative AI
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fannie Mae
provenance_date: '2026-11-09'
provider_name: Fannie Mae
provider_slug: fannie-mae
slug: fannie-mae-ai-preferences
source_date: '2026-11-09'
source_filename: fannie-mae-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fanniemae.com/about-us/legal-disclosure
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fannie Mae\naid: fannie-mae\nurl: https://www.fanniemae.com/about-us/legal-disclosure\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: upload or otherwise rely on Contents as training data or other use in connection with artificial intelligence\ntrain_genai:\n  stance: prohibited\n  text: modeling applications, including Generative AI\nai_use:\n  stance: prohibited\n  text: upload or otherwise rely on Contents as training data or other use in connection with artificial intelligence\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Unauthorized\
  \ attempts to upload, extract, or otherwise scrape Contents\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.fanniemae.com\n"
source_yaml_url: https://artifacts.apis.io/fannie-mae/ai-preferences/fannie-mae-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Fannie Mae's own page on 2026-11-09.
synthetic: false
tags:
- Housing
- Mortgage
- Finance
- Government-Sponsored Enterprise
- Fortune 100
---
