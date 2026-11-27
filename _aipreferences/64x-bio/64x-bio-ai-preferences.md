---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or permit or facilitate others to use the Site by automated electronic processes, “robots,” “spiders,” “scrapers,” “webcrawlers,” or other computer programs that monitor, copy, or download data or other content found on or accessed through the Site, whether current or archival.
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
    x-probed: https://64xbio.com
  train_ai:
    stance: conditional
    text: use the Site to develop new products and services (including, without limitation, for developing, training, and fine tuning artificial intelligence and machine learning models) without 64x Bio’s express written permission
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 64x Bio
provenance_date: '2026-11-09'
provider_name: 64x Bio
provider_slug: 64x-bio
slug: 64x-bio-ai-preferences
source_date: '2026-11-09'
source_filename: 64x-bio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://64xbio.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 64x Bio\naid: 64x-bio\nurl: https://64xbio.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Site to develop new products and services (including, without limitation, for developing, training,\n    and fine tuning artificial intelligence and machine learning models) without 64x Bio’s express written permission\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or permit or facilitate others to use the Site by automated electronic\
  \ processes, “robots,” “spiders,”\n    “scrapers,” “webcrawlers,” or other computer programs that monitor, copy, or download data or other content\n    found on or accessed through the Site, whether current or archival.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://64xbio.com\n"
source_yaml_url: https://artifacts.apis.io/64x-bio/ai-preferences/64x-bio-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from 64x Bio's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Biotechnology
- Synthetic Biology
- Gene Therapy
- Cell and Gene Therapy
- Biomanufacturing
- Cell Line Engineering
- Life Sciences
---
