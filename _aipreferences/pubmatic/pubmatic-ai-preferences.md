---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, site search/retrieval application or other manual or automatic device to retrieve, index, “scrape,” “data mine” or in any way gather Site content or reproduce or circumvent the navigational structure or presentation of the Site without our express prior written consent.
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
    llms_txt_url: https://pubmatic.com/llms.txt
    x-probed: https://pubmatic.com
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
name: PubMatic
provenance_date: '2026-11-10'
provider_name: PubMatic
provider_slug: pubmatic
slug: pubmatic-ai-preferences
source_date: '2026-11-10'
source_filename: pubmatic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pubmatic.com/legal/website-terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PubMatic\naid: pubmatic\nurl: https://pubmatic.com/legal/website-terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://pubmatic.com/legal/developer-terms-use/\n  - https://pubmatic.com/legal/website-terms-of-service/\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, site search/retrieval application or other manual or automatic device to retrieve,\n    index, “scrape,” “data mine” or in\
  \ any way gather Site content or reproduce or circumvent the navigational structure\n    or presentation of the Site without our express prior written consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://pubmatic.com/llms.txt\n  x-probed: https://pubmatic.com\n"
source_yaml_url: https://artifacts.apis.io/pubmatic/ai-preferences/pubmatic-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PubMatic's own page on 2026-11-10.
synthetic: false
tags:
- Advertising
- AdTech
- Programmatic Advertising
- Supply Side Platform
- Header Bidding
- Open Wrap
- Prebid
- OpenRTB
- Connected TV
- CTV
- Mobile Advertising
- Commerce Media
- Retail Media
- Identity
- Curation
- Auction Packages
- AI Agents
---
