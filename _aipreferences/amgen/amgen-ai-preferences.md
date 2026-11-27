---
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search/retrieval application or other automated device, process or means to access, retrieve, scrape or index any portion of the Services
  agent_onboarding:
    stance: prohibited
    text: or create more than one Account by automated means or under false or fraudulent pretenses
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: utilize or employ Amgen Content or Services in any generative or other artificial intelligence algorithms, models, software, tools, technologies, or systems
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.amgen.com
  train_ai:
    stance: prohibited
    text: utilize or employ Amgen Content or Services in any generative or other artificial intelligence algorithms, models, software, tools, technologies, or systems
  train_genai:
    stance: prohibited
    text: utilize or employ Amgen Content or Services in any generative or other artificial intelligence algorithms, models, software, tools, technologies, or systems
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amgen
provenance_date: '2026-11-09'
provider_name: Amgen
provider_slug: amgen
slug: amgen-ai-preferences
source_date: '2026-11-09'
source_filename: amgen-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.amgen.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amgen\naid: amgen\nurl: https://www.amgen.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: utilize or employ Amgen Content or Services in any generative or other artificial intelligence algorithms,\n    models, software, tools, technologies, or systems\ntrain_genai:\n  stance: prohibited\n  text: utilize or employ Amgen Content or Services in any generative or other artificial intelligence algorithms,\n    models, software, tools, technologies, or systems\nai_use:\n  stance: prohibited\n  text: utilize or employ Amgen Content or Services in any generative\
  \ or other artificial intelligence algorithms,\n    models, software, tools, technologies, or systems\nagent_onboarding:\n  stance: prohibited\n  text: or create more than one Account by automated means or under false or fraudulent pretenses\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search/retrieval application or other automated device, process or means to\n    access, retrieve, scrape or index any portion of the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.amgen.com\n"
source_yaml_url: https://artifacts.apis.io/amgen/ai-preferences/amgen-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 5 quoted statements, read from Amgen's own page on 2026-11-09.
synthetic: false
tags:
- Biotechnology
- Biopharmaceutical
- Oncology
- inflammation
- Cardiovascular
- Rare Disease
- Biosimilars
- Life Sciences
- Fortune 500
---
