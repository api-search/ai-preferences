---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape the Services beyond a reasonable rate
  agent_onboarding:
    stance: prohibited
    text: Introduce malware, automate account creation, scrape the Services beyond a reasonable rate, or interfere with other users.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: To generate responses, we send your prompts and relevant project context to third-party AI providers (currently OpenAI, Anthropic, and Google).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://codewisp.ai
  train_ai:
    stance: allowed
    text: You also grant us the right to analyze Your Content and use it to train, evaluate, and improve our AI features and models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Codewisp
provenance_date: '2026-11-09'
provider_name: Codewisp
provider_slug: codewisp
slug: codewisp-ai-preferences
source_date: '2026-11-09'
source_filename: codewisp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://codewisp.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Codewisp\naid: codewisp\nurl: https://codewisp.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: You also grant us the right to analyze Your Content and use it to train, evaluate, and improve our AI features\n    and models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: To generate responses, we send your prompts and relevant project context to third-party AI providers (currently\n    OpenAI, Anthropic, and Google).\nagent_onboarding:\n  stance: prohibited\n  text: Introduce malware, automate account creation, scrape the Services beyond a reasonable\
  \ rate, or interfere\n    with other users.\nagent_actions:\n  stance: conditional\n  text: scrape the Services beyond a reasonable rate\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://codewisp.ai\n"
source_yaml_url: https://artifacts.apis.io/codewisp/ai-preferences/codewisp-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Codewisp's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Game Development
- Artificial Intelligence
- Generative AI
- No-Code
- Games
- Developer Tools
- Y Combinator
---
