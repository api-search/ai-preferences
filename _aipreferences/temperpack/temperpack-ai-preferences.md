---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated tool, script, bot, spider, crawler, scraper, or other automated means to access, collect, copy, index, or download any content from the Site without Temperpack's prior written consent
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
    llms_txt_url: https://www.temperpack.com/llms.txt
    x-probed: https://www.temperpack.com
  train_ai:
    stance: prohibited
    text: using any content from the Site — including text, images, product descriptions, technical specifications, or other materials — to develop, train, fine-tune, or otherwise improve any artificial intelligence, machine learning, large language model, or similar automated system
  train_genai:
    stance: prohibited
    text: to develop, train, fine-tune, or otherwise improve any artificial intelligence, machine learning, large language model, or similar automated system
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TemperPack
provenance_date: '2026-11-10'
provider_name: TemperPack
provider_slug: temperpack
slug: temperpack-ai-preferences
source_date: '2026-11-10'
source_filename: temperpack-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.temperpack.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TemperPack\naid: temperpack\nurl: https://www.temperpack.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: using any content from the Site — including text, images, product descriptions, technical specifications,\n    or other materials — to develop, train, fine-tune, or otherwise improve any artificial intelligence, machine\n    learning, large language model, or similar automated system\ntrain_genai:\n  stance: prohibited\n  text: to develop, train, fine-tune, or otherwise improve any artificial intelligence, machine learning, large\n    language model, or similar automated system\n\
  ai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automated tool, script, bot, spider, crawler, scraper, or other automated means to access, collect,\n    copy, index, or download any content from the Site without Temperpack's prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.temperpack.com/llms.txt\n  x-probed: https://www.temperpack.com\n"
source_yaml_url: https://artifacts.apis.io/temperpack/ai-preferences/temperpack-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from TemperPack's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Packaging
- Sustainable Packaging
- Cold Chain
- Logistics
- Supply Chain
- Manufacturing
- Life Sciences
- Food and Beverage
- Materials
---
