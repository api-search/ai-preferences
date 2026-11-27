---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (i) permission to use any data mining, robots, or similar data gathering or extraction methods
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: use the Services or any Site Content with any other platform, software, software solution, or other manual or automatic tools (including, but not limited to, any third party artificial intelligence or machine learning tool (“AI Tool”) or large language model (“LLM”) or API)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.tegus.com
  train_ai:
    stance: prohibited
    text: You shall not (i) use the Services or Site Content for the purposes of developing a competitive product or service or to carry out benchmarking or (ii) use the Services or any Site Content with any other platform, software, software solution, or other manual or automatic tools (including, but not limited to, any third party artificial intelligence or machine learning tool
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tegus
provenance_date: '2026-11-10'
provider_name: Tegus
provider_slug: tegus
slug: tegus-ai-preferences
source_date: '2026-11-10'
source_filename: tegus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tegus.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tegus\naid: tegus\nurl: https://tegus.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not (i) use the Services or Site Content for the purposes of developing a competitive product\n    or service or to carry out benchmarking or (ii) use the Services or any Site Content with any other platform,\n    software, software solution, or other manual or automatic tools (including, but not limited to, any third party\n    artificial intelligence or machine learning tool\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: use the Services or\
  \ any Site Content with any other platform, software, software solution, or other manual\n    or automatic tools (including, but not limited to, any third party artificial intelligence or machine learning\n    tool (“AI Tool”) or large language model (“LLM”) or API)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (i) permission to use any data mining, robots, or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.tegus.com\n"
source_yaml_url: https://artifacts.apis.io/tegus/ai-preferences/tegus-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Tegus's own page on 2026-11-10.
synthetic: false
tags:
- Investment Research
- Expert Networks
- Market Intelligence
- Financial Data
- Transcripts
- Private Markets
- Equity Research
- Acquired
---
