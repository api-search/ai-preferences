---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Members agree that they will not use any robot, spider, or other automatic device, or manual process to monitor or copy our web pages or the content contained therein without prior written permission of an authorized officer of Renew Financial.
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
    llms_txt_url: null
    x-probed: https://renewfinancial.com
  train_ai:
    stance: prohibited
    text: any form of data extraction or data mining, or other commercial exploitation of any kind, without prior written permission of an authorized officer of Renew Financial is strictly prohibited.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Renew Financial
provenance_date: '2026-11-10'
provider_name: Renew Financial
provider_slug: renew-financial
slug: renew-financial-ai-preferences
source_date: '2026-11-10'
source_filename: renew-financial-ai-preferences.yml
source_heading: AI Preferences
source_page: https://renewfinancial.com/terms-use-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Renew Financial\naid: renew-financial\nurl: https://renewfinancial.com/terms-use-agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: any form of data extraction or data mining, or other commercial exploitation of any kind, without prior\n    written permission of an authorized officer of Renew Financial is strictly prohibited.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Members agree that they will not use any robot, spider, or other automatic\
  \ device, or manual process to\n    monitor or copy our web pages or the content contained therein without prior written permission of an authorized\n    officer of Renew Financial.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://renewfinancial.com\n"
source_yaml_url: https://artifacts.apis.io/renew-financial/ai-preferences/renew-financial-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Renew Financial's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Financial Services
- Lending
- Consumer Finance
- PACE Financing
- Home Improvement
- Clean Energy
- Energy Efficiency
- Solar
- Real Estate
---
