---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Use of the AI Features remains optional for the Customer.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://filigran.io/llms.txt
    x-probed: https://filigran.io
  train_ai:
    stance: prohibited
    text: Filigran represents and warrants that Customer Data is not used to train the AI Features’ underlying models.
  train_genai:
    stance: prohibited
    text: Filigran represents and warrants that Customer Data is not used to train the AI Features’ underlying models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Filigran
provenance_date: '2026-11-09'
provider_name: Filigran
provider_slug: filigran
slug: filigran-ai-preferences
source_date: '2026-11-09'
source_filename: filigran-ai-preferences.yml
source_heading: AI Preferences
source_page: https://filigran.io/mssa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Filigran\naid: filigran\nurl: https://filigran.io/mssa\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Filigran represents and warrants that Customer Data is not used to train the AI Features’ underlying models.\ntrain_genai:\n  stance: prohibited\n  text: Filigran represents and warrants that Customer Data is not used to train the AI Features’ underlying models.\nai_use:\n  stance: conditional\n  text: Use of the AI Features remains optional for the Customer.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://filigran.io/llms.txt\n  x-probed: https://filigran.io\n"
source_yaml_url: https://artifacts.apis.io/filigran/ai-preferences/filigran-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Filigran's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cybersecurity
- Threat Intelligence
- OpenCTI
- OpenAEV
- STIX
- GraphQL
- Breach and Attack Simulation
- Open Source
- Security
---
