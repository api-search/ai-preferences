---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using manual or automated software or other means to access, “scrape,” “crawl” or “spider” any pages contained in the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: (b) analyzed by our artificial intelligence models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://goknit.com
  train_ai:
    stance: allowed
    text: Your Content may be (a) used by us to train our artificial intelligence models that aggregate and evaluate survey data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Knit
provenance_date: '2026-11-09'
provider_name: Knit
provider_slug: goknit-com
slug: goknit-com-ai-preferences
source_date: '2026-11-09'
source_filename: goknit-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://goknit.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Knit\naid: goknit-com\nurl: https://goknit.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Your Content may be (a) used by us to train our artificial intelligence models that aggregate and evaluate\n    survey data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: (b) analyzed by our artificial intelligence models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using manual or automated software or other means to access, “scrape,” “crawl” or “spider” any pages contained\n    in\
  \ the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://goknit.com\n"
source_yaml_url: https://artifacts.apis.io/goknit-com/ai-preferences/goknit-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Knit's own page on 2026-11-09.
synthetic: false
tags:
- Research
- Market Research
- Consumer Insights
- Artificial Intelligence
- Surveys
- Quantitative
- Qualitative
- Brand Insights
---
