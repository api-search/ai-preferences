---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (f) use web scraping, web harvesting, or other data extraction methods to extract data from any Offering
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
    x-probed: https://liquidinstruments.com
  train_ai:
    stance: conditional
    text: developing, training, fine-tuning, testing, and improving machine learning and artificial intelligence models, including models incorporated into or used in connection with any of Our products and services
  train_genai:
    stance: conditional
    text: developing, training, fine-tuning, testing, and improving machine learning and artificial intelligence models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Liquid Instruments
provenance_date: '2026-11-09'
provider_name: Liquid Instruments
provider_slug: liquid-instruments
slug: liquid-instruments-ai-preferences
source_date: '2026-11-09'
source_filename: liquid-instruments-ai-preferences.yml
source_heading: AI Preferences
source_page: https://liquidinstruments.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Liquid Instruments\naid: liquid-instruments\nurl: https://liquidinstruments.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://liquidinstruments.com/terms-of-use/\n  - https://liquidinstruments.com/terms/acceptable-use-policy/\ntrain_ai:\n  stance: conditional\n  text: developing, training, fine-tuning, testing, and improving machine learning and artificial intelligence models,\n    including models incorporated into or used in connection with any of Our products and services\ntrain_genai:\n  stance: conditional\n  text: developing, training, fine-tuning, testing, and\
  \ improving machine learning and artificial intelligence models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (f) use web scraping, web harvesting, or other data extraction methods to extract data from any Offering\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://liquidinstruments.com\n"
source_yaml_url: https://artifacts.apis.io/liquid-instruments/ai-preferences/liquid-instruments-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Liquid Instruments's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Test and Measurement
- Instrumentation
- Hardware
- Oscilloscope
- Spectrum Analyzer
- Data Acquisition
- FPGA
- Photonics
- Scientific Instruments
- Electronics
- Laboratory
---
