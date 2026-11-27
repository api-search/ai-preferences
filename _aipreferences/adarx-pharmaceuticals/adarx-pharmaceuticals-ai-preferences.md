---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: it is a violation of the Terms to conduct, facilitate, authorise or permit any text or data mining or web scraping of the Site or any Content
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
    x-probed: https://www.adarx.com
  train_ai:
    stance: prohibited
    text: it is a violation of the Terms to conduct, facilitate, authorise or permit any text or data mining or web scraping of the Site or any Content, or to use any automated analytical technique aimed at analysing Content text or data in digital form, for any purpose including the development, training, fine-tuning or validation of AI systems or models.
  train_genai:
    stance: prohibited
    text: for any purpose including the development, training, fine-tuning or validation of AI systems or models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ADARx Pharmaceuticals
provenance_date: '2026-11-09'
provider_name: ADARx Pharmaceuticals
provider_slug: adarx-pharmaceuticals
slug: adarx-pharmaceuticals-ai-preferences
source_date: '2026-11-09'
source_filename: adarx-pharmaceuticals-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.adarx.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ADARx Pharmaceuticals\naid: adarx-pharmaceuticals\nurl: https://www.adarx.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: it is a violation of the Terms to conduct, facilitate, authorise or permit any text or data mining or web\n    scraping of the Site or any Content, or to use any automated analytical technique aimed at analysing Content\n    text or data in digital form, for any purpose including the development, training, fine-tuning or validation\n    of AI systems or models.\ntrain_genai:\n  stance: prohibited\n  text: for any purpose including the development,\
  \ training, fine-tuning or validation of AI systems or models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: it is a violation of the Terms to conduct, facilitate, authorise or permit any text or data mining or web\n    scraping of the Site or any Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.adarx.com\n"
source_yaml_url: https://artifacts.apis.io/adarx-pharmaceuticals/ai-preferences/adarx-pharmaceuticals-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from ADARx Pharmaceuticals's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Biotechnology
- Biopharmaceutical
- RNA Therapeutics
- siRNA
- RNA Editing
- Clinical Trials
- Rare Disease
- Drug Development
- Life Sciences
- San Diego
- content-api
---
