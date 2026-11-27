---
api_specs:
- filename: benchmark-minerals-anodes-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Anodes API
  slug: benchmark-minerals-anodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-anodes-api-openapi.yml
- filename: benchmark-minerals-black-mass-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Black Mass API
  slug: benchmark-minerals-black-mass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-black-mass-api-openapi.yml
- filename: benchmark-minerals-cathodes-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Cathodes API
  slug: benchmark-minerals-cathodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-cathodes-api-openapi.yml
- filename: benchmark-minerals-cobalt-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Cobalt API
  slug: benchmark-minerals-cobalt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-cobalt-api-openapi.yml
- filename: benchmark-minerals-electrolyte-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Electrolyte API
  slug: benchmark-minerals-electrolyte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-electrolyte-api-openapi.yml
- filename: benchmark-minerals-lithium-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Lithium API
  slug: benchmark-minerals-lithium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-lithium-api-openapi.yml
- filename: benchmark-minerals-lithium-ion-battery-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Lithium ion Battery API
  slug: benchmark-minerals-lithium-ion-battery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-lithium-ion-battery-api-openapi.yml
- filename: benchmark-minerals-lithium-ion-battery-raw-material-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Lithium ion Battery Raw Material API
  slug: benchmark-minerals-lithium-ion-battery-raw-material-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-lithium-ion-battery-raw-material-api-openapi.yml
- filename: benchmark-minerals-manganese-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Manganese API
  slug: benchmark-minerals-manganese-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-manganese-api-openapi.yml
- filename: benchmark-minerals-natural-graphite-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Natural Graphite API
  slug: benchmark-minerals-natural-graphite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-natural-graphite-api-openapi.yml
- filename: benchmark-minerals-nickel-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Nickel API
  slug: benchmark-minerals-nickel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-nickel-api-openapi.yml
- filename: benchmark-minerals-rare-earths-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Rare Earths API
  slug: benchmark-minerals-rare-earths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-rare-earths-api-openapi.yml
- filename: benchmark-minerals-spotlight-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Spotlight API
  slug: benchmark-minerals-spotlight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-spotlight-api-openapi.yml
- filename: benchmark-minerals-synthetic-graphite-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Synthetic Graphite API
  slug: benchmark-minerals-synthetic-graphite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-synthetic-graphite-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'This includes using (or permitting, authorising or attempting the use of): (a) any “robot”, “bot”, “spider”, “scraper” or other automated device, program, tool, algorithm, code, process or methodology to access, obtain, copy, monitor or republish any portion of the Sites'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: You must not upload, submit, paste, transmit, input or otherwise make available any Content, or any data published by, contained in, or accessible via the Sites or Services, to any third-party artificial intelligence, generative AI, large language model or machine learning service, whether or not such service uses that material for training, without Benchmark’s prior written consent.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.benchmarkminerals.com
  train_ai:
    stance: prohibited
    text: You shall not use, and Benchmark does not consent to the use of, all or any part of the Sites, or any data published by, or contained in, or accessible via, the Sites or any services provided via, or in relation to, the Sites for the purposes of developing, training, fine-tuning or validating any AI system or model.
  train_genai:
    stance: prohibited
    text: You shall not use, and Benchmark does not consent to the use of, all or any part of the Sites, or any data published by, or contained in, or accessible via, the Sites or any services provided via, or in relation to, the Sites for the purposes of developing, training, fine-tuning or validating any AI system or model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Benchmark Minerals
provenance_date: '2026-11-09'
provider_name: Benchmark Minerals
provider_slug: benchmark-minerals
slug: benchmark-minerals-ai-preferences
source_date: '2026-11-09'
source_filename: benchmark-minerals-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.benchmarkminerals.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Benchmark Minerals\naid: benchmark-minerals\nurl: https://www.benchmarkminerals.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not use, and Benchmark does not consent to the use of, all or any part of the Sites, or any data\n    published by, or contained in, or accessible via, the Sites or any services provided via, or in relation to,\n    the Sites for the purposes of developing, training, fine-tuning or validating any AI system or model.\ntrain_genai:\n  stance: prohibited\n  text: You shall not use, and Benchmark does not consent to the use of, all or any part\
  \ of the Sites, or any data\n    published by, or contained in, or accessible via, the Sites or any services provided via, or in relation to,\n    the Sites for the purposes of developing, training, fine-tuning or validating any AI system or model.\nai_use:\n  stance: prohibited\n  text: You must not upload, submit, paste, transmit, input or otherwise make available any Content, or any data\n    published by, contained in, or accessible via the Sites or Services, to any third-party artificial intelligence,\n    generative AI, large language model or machine learning service, whether or not such service uses that material\n    for training, without Benchmark’s prior written consent.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'This includes using (or permitting, authorising or attempting the use of): (a) any “robot”, “bot”, “spider”,\n    “scraper” or other automated device, program, tool, algorithm, code, process or methodology to\
  \ access, obtain,\n    copy, monitor or republish any portion of the Sites'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.benchmarkminerals.com\n"
source_yaml_url: https://artifacts.apis.io/benchmark-minerals/ai-preferences/benchmark-minerals-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Benchmark Minerals's own page on 2026-11-09.
synthetic: false
tags:
- Batteries
- Cobalt
- Critical Minerals
- Electric Vehicles
- Energy Transition
- Graphite
- Lithium
- Lithium-Ion
- Market Intelligence
- Mining
- Nickel
- Price Reporting
- Rare Earths
- Supply Chain
---
