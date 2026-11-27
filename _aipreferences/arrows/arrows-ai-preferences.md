---
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://arrows.to/llms.txt
    x-probed: https://arrows.to
  train_ai:
    stance: conditional
    text: Arrows will not use Customer Data or Output to train or fine-tune its own or any third party’s machine learning or other AI models without Customer’s prior written approval
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Arrows
provenance_date: '2026-11-09'
provider_name: Arrows
provider_slug: arrows
slug: arrows-ai-preferences
source_date: '2026-11-09'
source_filename: arrows-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arrows.to/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arrows\naid: arrows\nurl: https://arrows.to/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Arrows will not use Customer Data or Output to train or fine-tune its own or any third party’s machine learning\n    or other AI models without Customer’s prior written approval\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://arrows.to/llms.txt\n  x-probed: https://arrows.to\n"
source_yaml_url: https://artifacts.apis.io/arrows/ai-preferences/arrows-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Arrows's own page on 2026-11-09.
synthetic: false
tags:
- Sales
- Artificial Intelligence
- Automation
- CRM
- Software-as-a-Service
- Productivity
---
