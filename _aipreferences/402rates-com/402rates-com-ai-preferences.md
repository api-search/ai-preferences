---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: A customer may use an authorized automated client to submit requests and payment proofs.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Paid capabilities are offered exclusively to entrepreneurs, companies and other organizations acting for commercial or independent professional purposes, including automated agents acting for them.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://402rates.com/llms.txt
    x-probed: https://402rates.com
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
name: 402rates-com
provenance_date: '2026-11-09'
provider_name: 402rates-com
provider_slug: 402rates-com
slug: 402rates-com-ai-preferences
source_date: '2026-11-09'
source_filename: 402rates-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://402rates.com/data-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 402rates-com\naid: 402rates-com\nurl: https://402rates.com/data-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: A customer may use an authorized automated client to submit requests and payment proofs.\nagent_purchases:\n  stance: conditional\n  text: Paid capabilities are offered exclusively to entrepreneurs, companies and other organizations acting for\n    commercial or independent professional\
  \ purposes, including automated agents acting for them.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://402rates.com/llms.txt\n  x-probed: https://402rates.com\n"
source_yaml_url: https://artifacts.apis.io/402rates-com/ai-preferences/402rates-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from 402rates-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Data
- Blockchain
- Treasury
- USDC
---
