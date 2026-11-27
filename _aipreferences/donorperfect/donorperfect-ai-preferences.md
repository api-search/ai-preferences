---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not use any bots, scrapers, spiders, crawlers, or similar technologies on any component of the Services.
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
    llms_txt_url: https://www.donorperfect.com:443/llms.txt
    x-probed: https://donorperfect.com
  train_ai:
    stance: conditional
    text: Any use of Inputs or Outputs to fine-tune or improve AI models will use anonymized or de-identified information that does not identify you or your donors.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DonorPerfect
provenance_date: '2026-11-09'
provider_name: DonorPerfect
provider_slug: donorperfect
slug: donorperfect-ai-preferences
source_date: '2026-11-09'
source_filename: donorperfect-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.donorperfect.com:443/company/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DonorPerfect\naid: donorperfect\nurl: https://www.donorperfect.com:443/company/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Any use of Inputs or Outputs to fine-tune or improve AI models will use anonymized or de-identified information\n    that does not identify you or your donors.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not use any bots, scrapers, spiders, crawlers, or similar technologies on any component\
  \ of the\n    Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.donorperfect.com:443/llms.txt\n  x-probed: https://donorperfect.com\n"
source_yaml_url: https://artifacts.apis.io/donorperfect/ai-preferences/donorperfect-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from DonorPerfect's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fundraising
- Non-Profit
- CRM
- Software
---
