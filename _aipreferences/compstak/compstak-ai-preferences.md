---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Causing, allowing or assisting machines, bots, artificial intelligence agents, autonomous or semi-autonomous software, or automated services to access or use the Services without the express written permission of CompStak
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: to collect, extract, or harvest information from the Services for use as training data for, or as an input, retrieval source, or grounding corpus to, any artificial intelligence or machine learning model or system
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://compstak.com
  train_ai:
    stance: prohibited
    text: To train, fine-tune, ground, calibrate, validate, distill, or otherwise develop or improve any artificial intelligence or machine learning model, system, or technology
  train_genai:
    stance: prohibited
    text: (including any foundation model, large language model, or generative AI system)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Compstak
provenance_date: '2026-11-09'
provider_name: Compstak
provider_slug: compstak
slug: compstak-ai-preferences
source_date: '2026-11-09'
source_filename: compstak-ai-preferences.yml
source_heading: AI Preferences
source_page: https://compstak.com/legal#TermsOfUse
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Compstak\naid: compstak\nurl: https://compstak.com/legal#TermsOfUse\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: To train, fine-tune, ground, calibrate, validate, distill, or otherwise develop or improve any artificial\n    intelligence or machine learning model, system, or technology\ntrain_genai:\n  stance: prohibited\n  text: (including any foundation model, large language model, or generative AI system)\nai_use:\n  stance: prohibited\n  text: to collect, extract, or harvest information from the Services for use as training data for, or as an input,\n    retrieval\
  \ source, or grounding corpus to, any artificial intelligence or machine learning model or system\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Causing, allowing or assisting machines, bots, artificial intelligence agents, autonomous or semi-autonomous\n    software, or automated services to access or use the Services without the express written permission of CompStak\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://compstak.com\n"
source_yaml_url: https://artifacts.apis.io/compstak/ai-preferences/compstak-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Compstak's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Commercial Real Estate
- Real Estate Data
- CRE
- Lease Comps
- Sale Comps
- Property Data
- Market Intelligence
- Data
---
