---
api_specs:
- filename: symphonyos-openapi-generated.yml
  format: yaml
  label: SymphonyOS API
  slug: symphonyos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symphonyos/openapi/_ae-authored/symphonyos-openapi-generated.yml
- filename: symphonyos-campaigns-api-openapi.yml
  format: yaml
  label: SymphonyOS Campaigns API
  slug: symphonyos-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symphonyos/openapi/symphonyos-campaigns-api-openapi.yml
- filename: symphonyos-sym-api-openapi.yml
  format: yaml
  label: SymphonyOS Sym API
  slug: symphonyos-sym-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symphonyos/openapi/symphonyos-sym-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Develop or use any third-party applications that interact with our Services without our prior written consent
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
    llms_txt_url: https://symphonyos.co/llms.txt
    x-probed: https://symphonyos.co
  train_ai:
    stance: conditional
    text: We may use de-identified or aggregated data about how our Services and agents perform, which does not identify you or anyone else, for research and development, including to improve and train our own models, except for workspaces on our Enterprise plan.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SymphonyOS
provenance_date: '2026-11-10'
provider_name: SymphonyOS
provider_slug: symphonyos
slug: symphonyos-ai-preferences
source_date: '2026-11-10'
source_filename: symphonyos-ai-preferences.yml
source_heading: AI Preferences
source_page: https://symphonyos.co/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SymphonyOS\naid: symphonyos\nurl: https://symphonyos.co/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We may use de-identified or aggregated data about how our Services and agents perform, which does not identify\n    you or anyone else, for research and development, including to improve and train our own models, except for\n    workspaces on our Enterprise plan.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Develop or use\
  \ any third-party applications that interact with our Services without our prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://symphonyos.co/llms.txt\n  x-probed: https://symphonyos.co\n"
source_yaml_url: https://artifacts.apis.io/symphonyos/ai-preferences/symphonyos-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from SymphonyOS's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Music
- Platform
- Agents
---
