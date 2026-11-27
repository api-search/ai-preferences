---
api_specs:
- filename: askbase-com-openapi-generated.yml
  format: yaml
  label: AskBase API
  slug: askbase-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbase-com/openapi/_ae-authored/askbase-com-openapi-generated.yml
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
    text: AskBase’s AI answers your customers from the articles in your help centre, and drafts replies, articles, translations and suggested updates for your team to check.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://askbase.com
  train_ai:
    stance: prohibited
    text: We don’t use it to train AI models.
  train_genai:
    stance: prohibited
    text: We don’t use it to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AskBase
provenance_date: '2026-11-09'
provider_name: AskBase
provider_slug: askbase-com
slug: askbase-com-ai-preferences
source_date: '2026-11-09'
source_filename: askbase-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://askbase.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AskBase\naid: askbase-com\nurl: https://askbase.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don’t use it to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We don’t use it to train AI models.\nai_use:\n  stance: allowed\n  text: AskBase’s AI answers your customers from the articles in your help centre, and drafts replies, articles,\n    translations and suggested updates for your team to check.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://askbase.com\n"
source_yaml_url: https://artifacts.apis.io/askbase-com/ai-preferences/askbase-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from AskBase's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Knowledge Base
- Customer Service
- Software-as-a-Service
- Automation
---
