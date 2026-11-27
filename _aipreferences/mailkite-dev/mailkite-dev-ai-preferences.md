---
api_specs:
- filename: mailkite-dev-openapi-generated.yml
  format: yaml
  label: mailkite-dev API
  slug: mailkite-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailkite-dev/openapi/_ae-authored/mailkite-dev-openapi-generated.yml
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
    stance: allowed
    text: Optional inbox-agent and assistant features process your message content with our AI provider to produce results you request.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://mailkite.dev/llms.txt
    x-probed: https://mailkite.dev
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: mailkite-dev
provenance_date: '2026-11-10'
provider_name: mailkite-dev
provider_slug: mailkite-dev
slug: mailkite-dev-ai-preferences
source_date: '2026-11-10'
source_filename: mailkite-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mailkite.dev/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: mailkite-dev\naid: mailkite-dev\nurl: https://mailkite.dev/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Optional inbox-agent and assistant features process your message content with our AI provider to produce\n    results you request.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://mailkite.dev/llms.txt\n\
  \  x-probed: https://mailkite.dev\n"
source_yaml_url: https://artifacts.apis.io/mailkite-dev/ai-preferences/mailkite-dev-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from mailkite-dev's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Email
- Software-as-a-Service
- Communications
---
