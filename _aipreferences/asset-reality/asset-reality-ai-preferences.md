---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any "robot", "bot", "spider", "scraper" or other automated device, program, tool, algorithm, code, process, or methodology to access, obtain, copy, monitor, or republish any portion of our site or its data, content, or services.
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
    x-probed: https://assetreality.com
  train_ai:
    stance: prohibited
    text: You shall not conduct, facilitate, authorize, or permit any text or data mining or web scraping of our site or any services provided via our site, including for the development, training, fine-tuning, or validation of AI systems or models.
  train_genai:
    stance: prohibited
    text: you shall not use, and we do not consent to the use of, .our site or any data published on it for developing, training, fine-tuning, or validating any AI system or model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Asset Reality
provenance_date: '2026-11-09'
provider_name: Asset Reality
provider_slug: asset-reality
slug: asset-reality-ai-preferences
source_date: '2026-11-09'
source_filename: asset-reality-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.assetreality.com/terms/website-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Asset Reality\naid: asset-reality\nurl: https://www.assetreality.com/terms/website-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not conduct, facilitate, authorize, or permit any text or data mining or web scraping of our site\n    or any services provided via our site, including for the development, training, fine-tuning, or validation of\n    AI systems or models.\ntrain_genai:\n  stance: prohibited\n  text: you shall not use, and we do not consent to the use of, .our site or any data published on it for developing,\n    training, fine-tuning, or validating any AI system\
  \ or model.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Any \"robot\", \"bot\", \"spider\", \"scraper\" or other automated device, program, tool, algorithm, code, process,\n    or methodology to access, obtain, copy, monitor, or republish any portion of our site or its data, content,\n    or services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://assetreality.com\n"
source_yaml_url: https://artifacts.apis.io/asset-reality/ai-preferences/asset-reality-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Asset Reality's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Asset Recovery
- Crypto Custody
- Digital Assets
- Law Enforcement
- GovTech
- RegTech
- Compliance
- Fraud Prevention
- Blockchain Forensics
---
