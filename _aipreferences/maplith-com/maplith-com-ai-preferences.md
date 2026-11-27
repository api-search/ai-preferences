---
api_specs:
- filename: maplith-com-openapi-generated.yml
  format: yaml
  label: maplith-com API
  slug: maplith-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maplith-com/openapi/_ae-authored/maplith-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An agent key is read-only unless an admin of your workspace chooses otherwise.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Today that includes a model provider in the United States.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://maplith.com/llms.txt
    x-probed: https://maplith.com
  train_ai:
    stance: prohibited
    text: Maplith does not use your data to train models, does not use it to build another customer's map, and does not use it for its own purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: maplith-com
provenance_date: '2026-11-10'
provider_name: maplith-com
provider_slug: maplith-com
slug: maplith-com-ai-preferences
source_date: '2026-11-10'
source_filename: maplith-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://maplith.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: maplith-com\naid: maplith-com\nurl: https://maplith.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Maplith does not use your data to train models, does not use it to build another customer's map, and does\n    not use it for its own purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Today that includes a model provider in the United States.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: An agent key is read-only unless an admin of your workspace chooses otherwise.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://maplith.com/llms.txt\n  x-probed: https://maplith.com\n"
source_yaml_url: https://artifacts.apis.io/maplith-com/ai-preferences/maplith-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from maplith-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Automation
- Data Integration
- Knowledge Graph
- Platform
---
