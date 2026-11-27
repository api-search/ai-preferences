---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape, systematically extract, copy, or access data through automated means except as authorized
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
    x-probed: https://aminochain.io
  train_ai:
    stance: conditional
    text: use the Services or information obtained through them to develop or train a competing product or service without AminoChain’s written authorization
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AminoChain
provenance_date: '2026-11-09'
provider_name: AminoChain
provider_slug: aminochain
slug: aminochain-ai-preferences
source_date: '2026-11-09'
source_filename: aminochain-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aminochain.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AminoChain\naid: aminochain\nurl: https://aminochain.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Services or information obtained through them to develop or train a competing product or service\n    without AminoChain’s written authorization\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape, systematically extract, copy, or access data through automated means except as authorized\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aminochain.io\n"
source_yaml_url: https://artifacts.apis.io/aminochain/ai-preferences/aminochain-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from AminoChain's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Biotechnology
- Biomedical Research
- Biobanking
- Specimen Discovery
- Decentralized
- Healthcare
- Consent Management
---
