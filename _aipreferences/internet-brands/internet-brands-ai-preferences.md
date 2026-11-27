---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: It is expressly prohibited to post content to our sites and services using any automated means.
  agent_onboarding:
    stance: prohibited
    text: A user must create his/her or its account personally and manually and may not create accounts by any automated means.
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
    llms_txt_url: https://www.internetbrands.com/llms.txt
    x-probed: https://www.internetbrands.com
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
name: Internet Brands
provenance_date: '2026-11-09'
provider_name: Internet Brands
provider_slug: internet-brands
slug: internet-brands-ai-preferences
source_date: '2026-11-09'
source_filename: internet-brands-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.internetbrands.com/ibterms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Internet Brands\naid: internet-brands\nurl: https://www.internetbrands.com/ibterms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: A user must create his/her or its account personally and manually and may not create accounts by any automated\n    means.\nagent_actions:\n  stance: prohibited\n  text: It is expressly prohibited to post content to our sites and services using any automated means.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.internetbrands.com/llms.txt\n  x-probed: https://www.internetbrands.com\n"
source_yaml_url: https://artifacts.apis.io/internet-brands/ai-preferences/internet-brands-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Internet Brands's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Digital Media
- Health
- Legal
- Dental
- Automotive
- Software-as-a-Service
- Holding Company
---
