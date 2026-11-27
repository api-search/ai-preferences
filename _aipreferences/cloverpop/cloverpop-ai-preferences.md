---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (i) use or launch any automated system, including, "robots," "spiders," or "offline readers," that sends more request messages to our servers
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: THE SERVICES AVAILABLE ON THIS PLATFORM, WHICH, INCLUDE WITHOUT LIMITATION THIS WEBSITE AND OUR APP MAY RELY ON TECHNOLOGY SOLUTIONS
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://2095545.fs1.hubspotusercontent-na1.net/hubfs/2095545/Cloverpop%20LLMs.txt
    x-probed: https://www.cloverpop.com
  train_ai:
    stance: conditional
    text: We will use Customer Data only in order to provide the Free Service, Subscription Service and Consulting Services to you and only as permitted by applicable law, this Agreement, and our Privacy Policy
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cloverpop
provenance_date: '2026-11-09'
provider_name: Cloverpop
provider_slug: cloverpop
slug: cloverpop-ai-preferences
source_date: '2026-11-09'
source_filename: cloverpop-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cloverpop.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cloverpop\naid: cloverpop\nurl: https://www.cloverpop.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We will use Customer Data only in order to provide the Free Service, Subscription Service and Consulting\n    Services to you and only as permitted by applicable law, this Agreement, and our Privacy Policy\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: THE SERVICES AVAILABLE ON THIS PLATFORM, WHICH, INCLUDE WITHOUT LIMITATION THIS WEBSITE AND OUR APP MAY\n    RELY ON TECHNOLOGY SOLUTIONS\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: prohibited\n  text: (i) use or launch any automated system, including, \"robots,\" \"spiders,\" or \"offline readers,\" that sends\n    more request messages to our servers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://2095545.fs1.hubspotusercontent-na1.net/hubfs/2095545/Cloverpop%20LLMs.txt\n  x-probed: https://www.cloverpop.com\n"
source_yaml_url: https://artifacts.apis.io/cloverpop/ai-preferences/cloverpop-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Cloverpop's own page on 2026-11-09.
synthetic: false
tags:
- Decision Intelligence
- AI Assistant
- Business Analytics
- Supply Chain
- Sales & Marketing
- Pharma R&D
- Innovation
---
