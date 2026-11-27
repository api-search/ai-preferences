---
api_specs:
- filename: scrappy-gg-openapi-generated.yml
  format: yaml
  label: Scrappy.gg API
  slug: scrappy-gg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrappy-gg/openapi/_ae-authored/scrappy-gg-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may only sign in to, or automate, an account that is yours or that its holder has authorized you to use, and you must have the right to automate it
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
    content_signals: false
    llms_txt_url: https://scrappy.gg/llms.txt
    x-probed: https://scrappy.gg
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
name: Scrappy.gg
provenance_date: '2026-11-10'
provider_name: Scrappy.gg
provider_slug: scrappy-gg
slug: scrappy-gg-ai-preferences
source_date: '2026-11-10'
source_filename: scrappy-gg-ai-preferences.yml
source_heading: AI Preferences
source_page: https://scrappy.gg/docs/guides/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scrappy.gg\naid: scrappy-gg\nurl: https://scrappy.gg/docs/guides/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may only sign in to, or automate, an account that is yours or that its holder has authorized you to\n    use, and you must have the right to automate it\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://scrappy.gg/llms.txt\n  x-probed: https://scrappy.gg\n"
source_yaml_url: https://artifacts.apis.io/scrappy-gg/ai-preferences/scrappy-gg-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Scrappy.gg's own page on 2026-11-10.
synthetic: false
tags:
- Cloud Browser
- Automation
- Lead Generation
- AI Agents
- Web Scraping
- Company
---
