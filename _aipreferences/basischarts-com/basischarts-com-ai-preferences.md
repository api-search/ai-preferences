---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not bypass technical limits, overload endpoints, automate abusive request volume or scrape data in violation of a source’s rights or terms.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: When you supply an API key, you authorize Basis in your browser to send the prompt and relevant context to the provider you select.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.basischarts.com/llms.txt
    x-probed: https://www.basischarts.com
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
name: Basis Charts
provenance_date: '2026-11-09'
provider_name: Basis Charts
provider_slug: basischarts-com
slug: basischarts-com-ai-preferences
source_date: '2026-11-09'
source_filename: basischarts-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.basischarts.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Basis Charts\naid: basischarts-com\nurl: https://www.basischarts.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: When you supply an API key, you authorize Basis in your browser to send the prompt and relevant context\n    to the provider you select.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not bypass technical limits, overload endpoints, automate abusive request volume or scrape data in violation\n    of a source’s rights or\
  \ terms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.basischarts.com/llms.txt\n  x-probed: https://www.basischarts.com\n"
source_yaml_url: https://artifacts.apis.io/basischarts-com/ai-preferences/basischarts-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Basis Charts's own page on 2026-11-09.
synthetic: false
tags:
- Cryptocurrency
- Trading
- Charting
- Artificial Intelligence
- Research
- Free
---
