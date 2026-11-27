---
api_specs:
- filename: cermati-protect-openapi.json
  format: json
  label: Cermati Protect Generic Insurance API
  slug: cermati-protect-generic-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cermati/openapi/cermati-protect-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Menggunakan kode komputer otomatis, proses, program, robot, net crawler, spider, pemrosesan data, trawling atau kode komputer, proses, program atau sistem screen scraping alternatif.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: kegiatan otomatisasi dalam transaksi, jual beli, promosi, dsb
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.cermati.com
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
name: Cermati
provenance_date: '2026-11-09'
provider_name: Cermati
provider_slug: cermati
slug: cermati-ai-preferences
source_date: '2026-11-09'
source_filename: cermati-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cermati.com/pages/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cermati\naid: cermati\nurl: https://www.cermati.com/pages/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Menggunakan kode komputer otomatis, proses, program, robot, net crawler, spider, pemrosesan data, trawling\n    atau kode komputer, proses, program atau sistem screen scraping alternatif.\nagent_purchases:\n  stance: prohibited\n  text: kegiatan otomatisasi dalam transaksi,\
  \ jual beli, promosi, dsb\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cermati.com\n"
source_yaml_url: https://artifacts.apis.io/cermati/ai-preferences/cermati-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Cermati's own page on 2026-11-09.
synthetic: false
tags:
- Fintech
- Loans
- Credit Cards
- Insurance
- Investment
- Indonesia
---
