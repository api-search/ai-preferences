---
api_specs:
- filename: overleaf-openapi-generated.yml
  format: yaml
  label: Overleaf API
  slug: overleaf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overleaf/openapi/_ae-authored/overleaf-openapi-generated.yml
claim_count: 2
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
    text: If you use AI powered features or functionality of Overleaf (collectively, “Overleaf AI Tools”), this section shall apply.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://overleaf.com
  train_ai:
    stance: conditional
    text: We will not use your Inputs or Outputs to train or develop AI models except where this is part of the Services we provide to you (and for your exclusive benefit) without your consent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Overleaf
provenance_date: '2026-11-10'
provider_name: Overleaf
provider_slug: overleaf
slug: overleaf-ai-preferences
source_date: '2026-11-10'
source_filename: overleaf-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.overleaf.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Overleaf\naid: overleaf\nurl: https://www.overleaf.com/legal\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: We will not use your Inputs or Outputs to train or develop AI models except where this is part of the Services\n    we provide to you (and for your exclusive benefit) without your consent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: If you use AI powered features or functionality of Overleaf (collectively, “Overleaf AI Tools”), this section\n    shall apply.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://overleaf.com\n"
source_yaml_url: https://artifacts.apis.io/overleaf/ai-preferences/overleaf-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Overleaf's own page on 2026-11-10.
synthetic: false
tags:
- Collaboration
- LaTeX
- Cloud
- Academic
- Writing
- Company
---
