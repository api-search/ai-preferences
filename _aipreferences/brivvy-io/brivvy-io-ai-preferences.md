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
    text: The Service uses third-party AI models to generate, analyze, and refine content based on your Customer Content and voice configurations.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://brivvy.io/llms.txt
    x-probed: https://brivvy.io
  train_ai:
    stance: prohibited
    text: We do not use your Customer Content to train, fine-tune, or improve any AI or machine learning models, and we do not permit our third-party AI providers to do so.
  train_genai:
    stance: prohibited
    text: We do not use your Customer Content to train, fine-tune, or improve any AI or machine learning models, and we do not permit our third-party AI providers to do so.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Brivvy
provenance_date: '2026-11-09'
provider_name: Brivvy
provider_slug: brivvy-io
slug: brivvy-io-ai-preferences
source_date: '2026-11-09'
source_filename: brivvy-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://brivvy.io/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brivvy\naid: brivvy-io\nurl: https://brivvy.io/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Customer Content to train, fine-tune, or improve any AI or machine learning models, and\n    we do not permit our third-party AI providers to do so.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your Customer Content to train, fine-tune, or improve any AI or machine learning models, and\n    we do not permit our third-party AI providers to do so.\nai_use:\n  stance: allowed\n  text: The Service uses third-party AI models to generate, analyze, and refine\
  \ content based on your Customer Content\n    and voice configurations.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://brivvy.io/llms.txt\n  x-probed: https://brivvy.io\n"
source_yaml_url: https://artifacts.apis.io/brivvy-io/ai-preferences/brivvy-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Brivvy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Writing
- Marketing
- Collaboration
- Voice
- Software-as-a-Service
---
