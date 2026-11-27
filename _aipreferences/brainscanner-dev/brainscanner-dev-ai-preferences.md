---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An Agent may also edit files, run other commands, or perform repository and deployment operations when you separately authorize those capabilities.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Source you explicitly retrieve through an AI Agent may be processed by that Agent's provider under your separate settings and terms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://brainscanner.dev
  train_ai:
    stance: prohibited
    text: Brain Scanner does not use project contents to train its models or authorize third-party training.
  train_genai:
    stance: conditional
    text: Product consent is not training consent; any training use would require separate explicit agreement and controls.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Brain Scanner
provenance_date: '2026-11-09'
provider_name: Brain Scanner
provider_slug: brainscanner-dev
slug: brainscanner-dev-ai-preferences
source_date: '2026-11-09'
source_filename: brainscanner-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://brainscanner.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brain Scanner\naid: brainscanner-dev\nurl: https://brainscanner.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Brain Scanner does not use project contents to train its models or authorize third-party training.\ntrain_genai:\n  stance: conditional\n  text: Product consent is not training consent; any training use would require separate explicit agreement and\n    controls.\nai_use:\n  stance: conditional\n  text: Source you explicitly retrieve through an AI Agent may be processed by that Agent's provider under your\n    separate settings and terms.\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: An Agent may also edit files, run other commands, or perform repository and deployment operations when you\n    separately authorize those capabilities.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://brainscanner.dev\n"
source_yaml_url: https://artifacts.apis.io/brainscanner-dev/ai-preferences/brainscanner-dev-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Brain Scanner's own page on 2026-11-09.
synthetic: false
tags:
- AI Coding
- Code Review
- Session Replay
- Task Queue
---
