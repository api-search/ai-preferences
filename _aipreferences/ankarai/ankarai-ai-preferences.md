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
    text: Ankar shall use, and Customer hereby grants Ankar the right and license to use, Customer Content solely to provide the Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://ankar.ai
  train_ai:
    stance: prohibited
    text: Ankar shall not use (or authorise third parties to use) Customer Content to train, retrain, fine-tune or otherwise improve any artificial intelligence models
  train_genai:
    stance: prohibited
    text: Ankar shall not use (or authorise third parties to use) Customer Content to train, retrain, fine-tune or otherwise improve any artificial intelligence models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ankar.ai
provenance_date: '2026-11-09'
provider_name: ankar.ai
provider_slug: ankarai
slug: ankarai-ai-preferences
source_date: '2026-11-09'
source_filename: ankarai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ankar.ai/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ankar.ai\naid: ankarai\nurl: https://ankar.ai/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Ankar shall not use (or authorise third parties to use) Customer Content to train, retrain, fine-tune or\n    otherwise improve any artificial intelligence models\ntrain_genai:\n  stance: prohibited\n  text: Ankar shall not use (or authorise third parties to use) Customer Content to train, retrain, fine-tune or\n    otherwise improve any artificial intelligence models\nai_use:\n  stance: conditional\n  text: Ankar shall use, and Customer hereby grants Ankar the right and license\
  \ to use, Customer Content solely\n    to provide the Services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ankar.ai\n"
source_yaml_url: https://artifacts.apis.io/ankarai/ai-preferences/ankarai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from ankar.ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Patents
- Intellectual Property
- Legal Tech
- Patent Drafting
- Patent Prosecution
- IP Management
---
