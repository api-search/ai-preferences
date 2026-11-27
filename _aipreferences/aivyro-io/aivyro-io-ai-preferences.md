---
api_specs:
- filename: aivyro-io-openapi-generated.yml
  format: yaml
  label: Aivyro API
  slug: aivyro-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivyro-io/openapi/_ae-authored/aivyro-io-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Purchased lists, spam, and scraping without authorization and legally adequate provenance are not included in permitted use.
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
    content_signals: true
    llms_txt_url: https://www.aivyro.io/llms.txt
    x-probed: https://www.aivyro.io
  train_ai:
    stance: conditional
    text: These Terms do not grant authorization for general or inter-client training with Customer Data.
  train_genai:
    stance: conditional
    text: Any use for general model development, advertising, sale of data, enrichment for third parties, or independent benefit must have its own legal basis, adequate transparency, and, when necessary, specific authorization.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aivyro
provenance_date: '2026-11-09'
provider_name: Aivyro
provider_slug: aivyro-io
slug: aivyro-io-ai-preferences
source_date: '2026-11-09'
source_filename: aivyro-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.aivyro.io/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aivyro\naid: aivyro-io\nurl: https://legal.aivyro.io/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: These Terms do not grant authorization for general or inter-client training with Customer Data.\ntrain_genai:\n  stance: conditional\n  text: Any use for general model development, advertising, sale of data, enrichment for third parties, or independent\n    benefit must have its own legal basis, adequate transparency, and, when necessary, specific authorization.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: Purchased lists, spam, and scraping without authorization and legally adequate provenance are not included\n    in permitted use.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.aivyro.io/llms.txt\n  x-probed: https://www.aivyro.io\n"
source_yaml_url: https://artifacts.apis.io/aivyro-io/ai-preferences/aivyro-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Aivyro's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Revenue Engineering
- Platform
- CRM
- Analytics
---
