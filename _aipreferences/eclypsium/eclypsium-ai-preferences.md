---
claim_count: 2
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
    stance: allowed
    text: Eclypsium may use artificial intelligence, machine learning and similar technologies in connection with the development, operation, support, security and improvement of the Eclypsium Products.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://eclypsium.com/llms.txt
    x-probed: https://eclypsium.com
  train_ai:
    stance: conditional
    text: Eclypsium will not use Licensee Data or Output to train third-party general-purpose artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Eclypsium
provenance_date: '2026-11-09'
provider_name: Eclypsium
provider_slug: eclypsium
slug: eclypsium-ai-preferences
source_date: '2026-11-09'
source_filename: eclypsium-ai-preferences.yml
source_heading: AI Preferences
source_page: https://eclypsium.com/eula/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Eclypsium\naid: eclypsium\nurl: https://eclypsium.com/eula/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Eclypsium will not use Licensee Data or Output to train third-party general-purpose artificial intelligence\n    models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Eclypsium may use artificial intelligence, machine learning and similar technologies in connection with\n    the development, operation, support, security and improvement of the Eclypsium Products.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://eclypsium.com/llms.txt\n  x-probed: https://eclypsium.com\n"
source_yaml_url: https://artifacts.apis.io/eclypsium/ai-preferences/eclypsium-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Eclypsium's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Cybersecurity
- Firmware Security
- Supply Chain Security
- Hardware Security
- Infrastructure Security
- Endpoint Security
- Threat Detection
---
