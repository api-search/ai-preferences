---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'You agree that you will not (nor will you allow others to): sell, resell, reproduce, duplicate, scrape, copy or use for any commercial purposes any portion of this Site'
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
    content_signals: true
    llms_txt_url: https://www.everbank.com/llms.txt
    x-probed: https://www.everbank.com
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
name: EverBank
provenance_date: '2026-11-09'
provider_name: EverBank
provider_slug: everbank
slug: everbank-ai-preferences
source_date: '2026-11-09'
source_filename: everbank-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.everbank.com/legal/terms-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EverBank\naid: everbank\nurl: https://www.everbank.com/legal/terms-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'You agree that you will not (nor will you allow others to): sell, resell, reproduce, duplicate, scrape,\n    copy or use for any commercial purposes any portion of this Site'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ true\n  ai_txt_url: null\n  llms_txt_url: https://www.everbank.com/llms.txt\n  x-probed: https://www.everbank.com\n"
source_yaml_url: https://artifacts.apis.io/everbank/ai-preferences/everbank-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from EverBank's own page on 2026-11-09.
synthetic: false
tags:
- Financial Services
- Banking
- United States
- National Bank
- Deposits
- Commercial Banking
- Open Finance
---
