---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape or harvest data from the Platform without authorisation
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
    llms_txt_url: https://bandsaas.com/llms.txt
    x-probed: https://bandsaas.com
  train_ai:
    stance: conditional
    text: We will not use Your Content, including but not limited to music recordings, compositions, lyrics, artwork, or any other creative works, to train, develop, or improve any artificial intelligence, machine learning, or generative AI models without your express, informed, written consent.
  train_genai:
    stance: conditional
    text: We will not use Your Content, including but not limited to music recordings, compositions, lyrics, artwork, or any other creative works, to train, develop, or improve any artificial intelligence, machine learning, or generative AI models without your express, informed, written consent.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BandSaaS
provenance_date: '2026-11-09'
provider_name: BandSaaS
provider_slug: bandsaas-com
slug: bandsaas-com-ai-preferences
source_date: '2026-11-09'
source_filename: bandsaas-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bandsaas.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BandSaaS\naid: bandsaas-com\nurl: https://bandsaas.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We will not use Your Content, including but not limited to music recordings, compositions, lyrics, artwork,\n    or any other creative works, to train, develop, or improve any artificial intelligence, machine learning, or\n    generative AI models without your express, informed, written consent.\ntrain_genai:\n  stance: conditional\n  text: We will not use Your Content, including but not limited to music recordings, compositions, lyrics, artwork,\n    or any other creative works,\
  \ to train, develop, or improve any artificial intelligence, machine learning, or\n    generative AI models without your express, informed, written consent.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape or harvest data from the Platform without authorisation\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bandsaas.com/llms.txt\n  x-probed: https://bandsaas.com\n"
source_yaml_url: https://artifacts.apis.io/bandsaas-com/ai-preferences/bandsaas-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from BandSaaS's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Music
- Licensing
- Artists
- Platform
---
