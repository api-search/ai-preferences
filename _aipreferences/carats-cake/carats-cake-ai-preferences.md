---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to "scrape" or download data from any web pages contained in the Website
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: C&C MAY USE AUTOMATED SYSTEMS, INCLUDING MACHINE LEARNING MODELS AND ARTIFICIAL INTELLIGENCE TOOLS, TO PROCESS, CATEGORIZE, ENHANCE, AND RECOMMEND CONTENT.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://caratsandcake.com
  train_ai:
    stance: allowed
    text: This also includes the right to use Your Content and associated metadata to develop, train, test, and improve the machine learning models, algorithms, and AI tools that operate within the Website and Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Carats & Cake
provenance_date: '2026-11-09'
provider_name: Carats & Cake
provider_slug: carats-cake
slug: carats-cake-ai-preferences
source_date: '2026-11-09'
source_filename: carats-cake-ai-preferences.yml
source_heading: AI Preferences
source_page: https://caratsandcake.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Carats & Cake\naid: carats-cake\nurl: https://caratsandcake.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: This also includes the right to use Your Content and associated metadata to develop, train, test, and improve\n    the machine learning models, algorithms, and AI tools that operate within the Website and Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: C&C MAY USE AUTOMATED SYSTEMS, INCLUDING MACHINE LEARNING MODELS AND ARTIFICIAL INTELLIGENCE TOOLS, TO PROCESS,\n    CATEGORIZE, ENHANCE, AND RECOMMEND\
  \ CONTENT.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not use any manual or automated software, devices or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to \"scrape\" or download data\n    from any web pages contained in the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://caratsandcake.com\n"
source_yaml_url: https://artifacts.apis.io/carats-cake/ai-preferences/carats-cake-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Carats & Cake's own page on 2026-11-09.
synthetic: false
tags:
- Wedding
- Marketplace
- Vendors
- Planning
- Community
---
