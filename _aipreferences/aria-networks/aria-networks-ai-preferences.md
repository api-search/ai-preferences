---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: '"scrape," "crawl" or "spider" any web pages or other services contained on the Website'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Users of the Website, including any third parties accessing the Website through automated systems, are prohibited from (a) using any of the Content on the Website for Artificial Intelligence Purposes without first seeking our specific and express permission
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://arianetworks.com
  train_ai:
    stance: prohibited
    text: We do not consent to the Content on the Website being used, reproduced, or downloaded in any manner or by any third parties for the purposes of developing, training, or operating artificial intelligence or other machine learning systems
  train_genai:
    stance: prohibited
    text: sub-licensing or directing others to reproduce and/or otherwise use the Website content in any manner for purposes of training artificial intelligence technologies to generate text, audio, or video without our specific and express permission
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aria Networks
provenance_date: '2026-11-09'
provider_name: Aria Networks
provider_slug: aria-networks
slug: aria-networks-ai-preferences
source_date: '2026-11-09'
source_filename: aria-networks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arianetworks.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aria Networks\naid: aria-networks\nurl: https://arianetworks.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not consent to the Content on the Website being used, reproduced, or downloaded in any manner or by\n    any third parties for the purposes of developing, training, or operating artificial intelligence or other machine\n    learning systems\ntrain_genai:\n  stance: prohibited\n  text: sub-licensing or directing others to reproduce and/or otherwise use the Website content in any manner for\n    purposes of training artificial intelligence technologies to generate\
  \ text, audio, or video without our specific\n    and express permission\nai_use:\n  stance: prohibited\n  text: Users of the Website, including any third parties accessing the Website through automated systems, are prohibited\n    from (a) using any of the Content on the Website for Artificial Intelligence Purposes without first seeking\n    our specific and express permission\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: '\"scrape,\" \"crawl\" or \"spider\" any web pages or other services contained on the Website'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://arianetworks.com\n"
source_yaml_url: https://artifacts.apis.io/aria-networks/ai-preferences/aria-networks-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Aria Networks's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Networking
- Data Center
- Artificial Intelligence
- Infrastructure
- Telemetry
- Observability
- Ethernet
- Hardware
---
