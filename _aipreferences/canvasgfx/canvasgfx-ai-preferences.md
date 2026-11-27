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
    text: Envision AI is optional and disabled by default.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://canvasgfx.com
  train_ai:
    stance: prohibited
    text: (iii) Canvas will not use your inputs, prompts, or Outputs to train or fine-tune any Large Language Model or other similar generative artificial intelligence or machine learning system
  train_genai:
    stance: prohibited
    text: (iii) Canvas will not use your inputs, prompts, or Outputs to train or fine-tune any Large Language Model or other similar generative artificial intelligence or machine learning system
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Canvasgfx
provenance_date: '2026-11-09'
provider_name: Canvasgfx
provider_slug: canvasgfx
slug: canvasgfx-ai-preferences
source_date: '2026-11-09'
source_filename: canvasgfx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.canvasenvision.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Canvasgfx\naid: canvasgfx\nurl: https://www.canvasenvision.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: (iii) Canvas will not use your inputs, prompts, or Outputs to train or fine-tune any Large Language Model\n    or other similar generative artificial intelligence or machine learning system\ntrain_genai:\n  stance: prohibited\n  text: (iii) Canvas will not use your inputs, prompts, or Outputs to train or fine-tune any Large Language Model\n    or other similar generative artificial intelligence or machine learning system\nai_use:\n\
  \  stance: conditional\n  text: Envision AI is optional and disabled by default.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://canvasgfx.com\n"
source_yaml_url: https://artifacts.apis.io/canvasgfx/ai-preferences/canvasgfx-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Canvasgfx's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Manufacturing
- Artificial Intelligence
- Knowledge Management
- Cloud
---
