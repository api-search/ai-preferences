---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use robots, spiders, scrapers, automated extraction tools or similar technologies to access, copy, harvest or extract data from our websites, platforms or Services for any purpose without our express written permission.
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
    llms_txt_url: https://pvxpartners.com/llms.txt
    x-probed: https://www.pvxpartners.com
  train_ai:
    stance: conditional
    text: You may not use PvX Content, datasets, models or analytical outputs to train, fine-tune or develop competing artificial intelligence, machine-learning, financial-modelling or analytics products without our prior written approval.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pvx Partners
provenance_date: '2026-11-10'
provider_name: Pvx Partners
provider_slug: pvx-partners
slug: pvx-partners-ai-preferences
source_date: '2026-11-10'
source_filename: pvx-partners-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pvxpartners.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pvx Partners\naid: pvx-partners\nurl: https://pvxpartners.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You may not use PvX Content, datasets, models or analytical outputs to train, fine-tune or develop competing\n    artificial intelligence, machine-learning, financial-modelling or analytics products without our prior written\n    approval.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use robots, spiders,\
  \ scrapers, automated extraction tools or similar technologies to access,\n    copy, harvest or extract data from our websites, platforms or Services for any purpose without our express written\n    permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://pvxpartners.com/llms.txt\n  x-probed: https://www.pvxpartners.com\n"
source_yaml_url: https://artifacts.apis.io/pvx-partners/ai-preferences/pvx-partners-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Pvx Partners's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Financing
- User Acquisition
- Mobile Gaming
- Consumer App
- Analytics
- Venture Debt
---
