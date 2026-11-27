---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use, or permit or facilitate others to use, the Site by automated electronic processes, “robots,” “spiders,” “scrapers,” “webcrawlers,” or other computer programs that monitor, copy, or download data or other content found on or accessed through the Site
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
    llms_txt_url: null
    x-probed: https://circlepharma.com
  train_ai:
    stance: prohibited
    text: use the Site to develop new products and services (including, without limitation, for developing, training, and fine tuning artificial intelligence and machine learning models) without Circle Pharma’s express written permission
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Circle Pharma
provenance_date: '2026-11-09'
provider_name: Circle Pharma
provider_slug: circle-pharma
slug: circle-pharma-ai-preferences
source_date: '2026-11-09'
source_filename: circle-pharma-ai-preferences.yml
source_heading: AI Preferences
source_page: https://circlepharma.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Circle Pharma\naid: circle-pharma\nurl: https://circlepharma.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Site to develop new products and services (including, without limitation, for developing, training,\n    and fine tuning artificial intelligence and machine learning models) without Circle Pharma’s express written\n    permission\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use, or permit or facilitate others to\
  \ use, the Site by automated electronic processes, “robots,” “spiders,”\n    “scrapers,” “webcrawlers,” or other computer programs that monitor, copy, or download data or other content\n    found on or accessed through the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://circlepharma.com\n"
source_yaml_url: https://artifacts.apis.io/circle-pharma/ai-preferences/circle-pharma-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Circle Pharma's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Biotechnology
- Pharmaceuticals
- Oncology
- Drug Discovery
- Macrocycles
- Clinical Trials
- Life Sciences
- content-api
---
