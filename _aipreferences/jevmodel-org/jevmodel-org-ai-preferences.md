---
api_specs:
- filename: jevmodel-org-openapi-generated.yml
  format: yaml
  label: Jev Model Guide API
  slug: jevmodel-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jevmodel-org/openapi/_ae-authored/jevmodel-org-openapi-generated.yml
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
    text: Submitted state and questions are sent to the upstream model provider to produce the result and are not used by us for any other purpose.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://jevmodel.org/llms.txt
    x-probed: https://jevmodel.org
  train_ai:
    stance: prohibited
    text: to train models that imitate Jev output
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Jev Model Guide
provenance_date: '2026-11-09'
provider_name: Jev Model Guide
provider_slug: jevmodel-org
slug: jevmodel-org-ai-preferences
source_date: '2026-11-09'
source_filename: jevmodel-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://jevmodel.org/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jev Model Guide\naid: jevmodel-org\nurl: https://jevmodel.org/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: to train models that imitate Jev output\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Submitted state and questions are sent to the upstream model provider to produce the result and are not\n    used by us for any other purpose.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://jevmodel.org/llms.txt\n  x-probed: https://jevmodel.org\n"
source_yaml_url: https://artifacts.apis.io/jevmodel-org/ai-preferences/jevmodel-org-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Jev Model Guide's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Decision-Model
- Type Safe
---
