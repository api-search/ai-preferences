---
api_specs:
- filename: octocrawl-dev-openapi-generated.yml
  format: yaml
  label: octocrawl-dev API
  slug: octocrawl-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octocrawl-dev/openapi/_ae-authored/octocrawl-dev-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The preview and the hosted API obey robots.txt, and the hosted API offers no proxies, CAPTCHA solving or stealth.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'With an account, a json format’s modelFallback: true has Anthropic’s model (Claude Haiku 5.5) fill the required fields a page’s own data left empty. It sends that page’s content to Anthropic'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://octocrawl.dev/llms.txt
    x-probed: https://octocrawl.dev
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
name: octocrawl-dev
provenance_date: '2026-11-10'
provider_name: octocrawl-dev
provider_slug: octocrawl-dev
slug: octocrawl-dev-ai-preferences
source_date: '2026-11-10'
source_filename: octocrawl-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://octocrawl.dev/docs/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: octocrawl-dev\naid: octocrawl-dev\nurl: https://octocrawl.dev/docs/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'With an account, a json format’s modelFallback: true has Anthropic’s model (Claude Haiku 5.5) fill the\n    required fields a page’s own data left empty. It sends that page’s content to Anthropic'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The preview and the hosted API obey robots.txt, and the hosted API offers no proxies,\
  \ CAPTCHA solving or\n    stealth.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://octocrawl.dev/llms.txt\n  x-probed: https://octocrawl.dev\n"
source_yaml_url: https://artifacts.apis.io/octocrawl-dev/ai-preferences/octocrawl-dev-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from octocrawl-dev's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Web Scraping
- Data Extraction
- Software-as-a-Service
- Automation
---
