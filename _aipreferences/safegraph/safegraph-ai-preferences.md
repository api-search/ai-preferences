---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (3) attempt to circumvent any API limits, including, but not limited to, mass-registration of applications
  agent_onboarding:
    stance: prohibited
    text: (ii) create user accounts by automated means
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
    llms_txt_url: https://www.safegraph.com/llms.txt
    x-probed: https://www.safegraph.com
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
name: SafeGraph
provenance_date: '2026-11-10'
provider_name: SafeGraph
provider_slug: safegraph
slug: safegraph-ai-preferences
source_date: '2026-11-10'
source_filename: safegraph-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.safegraph.com/terms-of-services/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SafeGraph\naid: safegraph\nurl: https://www.safegraph.com/terms-of-services/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: (ii) create user accounts by automated means\nagent_actions:\n  stance: prohibited\n  text: (3) attempt to circumvent any API limits, including, but not limited to, mass-registration of applications\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.safegraph.com/llms.txt\n  x-probed: https://www.safegraph.com\n"
source_yaml_url: https://artifacts.apis.io/safegraph/ai-preferences/safegraph-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from SafeGraph's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data Analytics
- Location Intelligence
- Points of Interest
- Geospatial
- Geocoding
- Foot Traffic
- Data Delivery
---
