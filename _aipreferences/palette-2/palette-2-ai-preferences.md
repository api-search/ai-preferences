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
    stance: allowed
    text: We process prompts, reference material, and related context only to generate Outputs and operate the service
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://palettelabs.com/llms.txt
    x-probed: https://palettetechnology.com
  train_ai:
    stance: prohibited
    text: We do not use Customer Data or Outputs to train any model, whether our own or a third party's, and our agreements with model providers prohibit them from doing so.
  train_genai:
    stance: prohibited
    text: We do not use Customer Data or Outputs to train any model, whether our own or a third party's, and our agreements with model providers prohibit them from doing so.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Palette 2
provenance_date: '2026-11-10'
provider_name: Palette 2
provider_slug: palette-2
slug: palette-2-ai-preferences
source_date: '2026-11-10'
source_filename: palette-2-ai-preferences.yml
source_heading: AI Preferences
source_page: https://palettelabs.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Palette 2\naid: palette-2\nurl: https://palettelabs.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Data or Outputs to train any model, whether our own or a third party's, and our agreements\n    with model providers prohibit them from doing so.\ntrain_genai:\n  stance: prohibited\n  text: We do not use Customer Data or Outputs to train any model, whether our own or a third party's, and our agreements\n    with model providers prohibit them from doing so.\nai_use:\n  stance: allowed\n  text: We process prompts, reference material, and related context only\
  \ to generate Outputs and operate the service\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://palettelabs.com/llms.txt\n  x-probed: https://palettetechnology.com\n"
source_yaml_url: https://artifacts.apis.io/palette-2/ai-preferences/palette-2-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Palette 2's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Generative AI
- Video Generation
- Media
- Content Generation
- Multi-Modal
- Creative Tools
---
