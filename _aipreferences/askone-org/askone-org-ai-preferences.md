---
api_specs:
- filename: askone-org-openapi-generated.yml
  format: yaml
  label: AskOne API
  slug: askone-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askone-org/openapi/_ae-authored/askone-org-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scraping at scale, probing for vulnerabilities without our written permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AI moderation classifies it first and holds uncertain questions, and any using a word on our short list of known offensive words, for a person
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://askone.org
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
name: AskOne
provenance_date: '2026-11-09'
provider_name: AskOne
provider_slug: askone-org
slug: askone-org-ai-preferences
source_date: '2026-11-09'
source_filename: askone-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://askone.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AskOne\naid: askone-org\nurl: https://askone.org/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI moderation classifies it first and holds uncertain questions, and any using a word on our short list\n    of known offensive words, for a person\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scraping at scale, probing for vulnerabilities without our written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://askone.org\n"
source_yaml_url: https://artifacts.apis.io/askone-org/ai-preferences/askone-org-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AskOne's own page on 2026-11-09.
synthetic: false
tags:
- Moderation
- LiveQ&A
- Audience Engagement
- Webinar Tools
- Free Platform
---
