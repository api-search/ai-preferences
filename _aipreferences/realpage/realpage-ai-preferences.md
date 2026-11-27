---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, crawler, deep-links, data-mining, data-gathering, extraction tool, or other automatic device or manual process to monitor, copy, harvest, gather or “scrape” any portion of the Website or Content;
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
    x-probed: https://www.realpage.com
  train_ai:
    stance: prohibited
    text: Reproduce or otherwise use the Website or Content in any manner for the purpose of training any form of artificial intelligence technologies;
  train_genai:
    stance: prohibited
    text: Reproduce or otherwise use the Website or Content in any manner for the purpose of training any form of artificial intelligence technologies;
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RealPage
provenance_date: '2026-11-10'
provider_name: RealPage
provider_slug: realpage
slug: realpage-ai-preferences
source_date: '2026-11-10'
source_filename: realpage-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.realpage.com/legal/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RealPage\naid: realpage\nurl: https://www.realpage.com/legal/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Reproduce or otherwise use the Website or Content in any manner for the purpose of training any form of\n    artificial intelligence technologies;\ntrain_genai:\n  stance: prohibited\n  text: Reproduce or otherwise use the Website or Content in any manner for the purpose of training any form of\n    artificial intelligence technologies;\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: Use any robot, spider, crawler, deep-links, data-mining, data-gathering, extraction tool, or other automatic\n    device or manual process to monitor, copy, harvest, gather or “scrape” any portion of the Website or Content;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.realpage.com\n"
source_yaml_url: https://artifacts.apis.io/realpage/ai-preferences/realpage-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from RealPage's own page on 2026-11-10.
synthetic: false
tags:
- Property Management
- Multifamily
- Rental Housing
- Revenue Management
- Leasing
- PropTech
- Resident Experience
---
