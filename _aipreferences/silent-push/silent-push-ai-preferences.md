---
api_specs:
- filename: silent-push-web-scanner.postman_collection.json
  format: json
  label: Silent Push API
  slug: silent-push-api
  spec_type: Postman
  url: https://artifacts.apis.io/silent-push/postman/silent-push-web-scanner.postman_collection.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any automated use of the system, such as scraping the Websites, automated scripts, spiders, robots, crawlers, harvesting or data mining tools or the like
  agent_onboarding:
    stance: prohibited
    text: You must not employ any techniques or make use of any services, automated or otherwise, designed to misrepresent your activity on the Service, including without limitation by the use of bots, botnets, scripts, apps, plugins, extensions or other automated means to register accounts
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
    x-probed: https://www.silentpush.com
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
name: Silent Push
provenance_date: '2026-11-10'
provider_name: Silent Push
provider_slug: silent-push
slug: silent-push-ai-preferences
source_date: '2026-11-10'
source_filename: silent-push-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.silentpush.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Silent Push\naid: silent-push\nurl: https://www.silentpush.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You must not employ any techniques or make use of any services, automated or otherwise, designed to misrepresent\n    your activity on the Service, including without limitation by the use of bots, botnets, scripts, apps, plugins,\n    extensions or other automated means to register accounts\nagent_actions:\n  stance: prohibited\n\
  \  text: any automated use of the system, such as scraping the Websites, automated scripts, spiders, robots, crawlers,\n    harvesting or data mining tools or the like\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.silentpush.com\n"
source_yaml_url: https://artifacts.apis.io/silent-push/ai-preferences/silent-push-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Silent Push's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Threat Intelligence
- Cybersecurity
- DNS
- Domain Intelligence
- Passive DNS
- Data Enrichment
- Threat Feeds
- WHOIS
- MCP
---
