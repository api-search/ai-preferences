---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any manual or automated software, devices, or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools, or the like) to “scrape” or download data from any web pages or components of the Services.
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple Accounts on the Services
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
    x-probed: https://www.parsebiosciences.com
  train_ai:
    stance: allowed
    text: your User Content may be used by Parse Biosciences, or third-party providers of AI Tools, to train, develop, enhance, evolve, and improve AI Tools and other artificial intelligence models, algorithms, and related technology, products, and services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Parse Biosciences
provenance_date: '2026-11-10'
provider_name: Parse Biosciences
provider_slug: parse-biosciences
slug: parse-biosciences-ai-preferences
source_date: '2026-11-10'
source_filename: parse-biosciences-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.parsebiosciences.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Parse Biosciences\naid: parse-biosciences\nurl: https://www.parsebiosciences.com/legal/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: your User Content may be used by Parse Biosciences, or third-party providers of AI Tools, to train, develop,\n    enhance, evolve, and improve AI Tools and other artificial intelligence models, algorithms, and related technology,\n    products, and services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts\
  \ to produce multiple Accounts on the Services\nagent_actions:\n  stance: prohibited\n  text: use any manual or automated software, devices, or other processes (including but not limited to spiders,\n    robots, scrapers, crawlers, avatars, data mining tools, or the like) to “scrape” or download data from any web\n    pages or components of the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.parsebiosciences.com\n"
source_yaml_url: https://artifacts.apis.io/parse-biosciences/ai-preferences/parse-biosciences-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Parse Biosciences's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Biotechnology
- Life Sciences
- Genomics
- Single-Cell Sequencing
- Bioinformatics
- Scientific Software
- Data Analysis
- Laboratory
- Research
---
