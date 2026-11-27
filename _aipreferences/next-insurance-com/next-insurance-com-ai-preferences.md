---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempting to access or search the Services or engaging in any automated use of the System, such as using scripts, spiders, crawlers, data mining tools, or the like to collect data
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
    llms_txt_url: https://www.nextinsurance.com:443/llms.txt
    x-probed: https://www.next-insurance.com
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
name: Next Insurance
provenance_date: '2026-11-10'
provider_name: Next Insurance
provider_slug: next-insurance-com
slug: next-insurance-com-ai-preferences
source_date: '2026-11-10'
source_filename: next-insurance-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nextinsurance.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Next Insurance\naid: next-insurance-com\nurl: https://www.nextinsurance.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempting to access or search the Services or engaging in any automated use of the System, such as using\n    scripts, spiders, crawlers, data mining tools, or the like to collect data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.nextinsurance.com:443/llms.txt\n  x-probed: https://www.next-insurance.com\n"
source_yaml_url: https://artifacts.apis.io/next-insurance-com/ai-preferences/next-insurance-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Next Insurance's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Insurance
- Small Business
- Fintech
- US
---
