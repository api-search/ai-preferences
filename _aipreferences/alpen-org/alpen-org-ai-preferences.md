---
api_specs:
- filename: alpen-org-openapi-generated.yml
  format: yaml
  label: Alpen Labs API
  slug: alpen-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpen-org/openapi/_ae-authored/alpen-org-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise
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
    llms_txt_url: https://www.alpen.org/llms.txt
    x-probed: https://www.alpen.org
  train_ai:
    stance: prohibited
    text: We do not use Alpen Chat conversations to train machine-learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Alpen Labs
provenance_date: '2026-11-09'
provider_name: Alpen Labs
provider_slug: alpen-org
slug: alpen-org-ai-preferences
source_date: '2026-11-09'
source_filename: alpen-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.alpen.org/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alpen Labs\naid: alpen-org\nurl: https://www.alpen.org/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Alpen Chat conversations to train machine-learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.alpen.org/llms.txt\n  x-probed: https://www.alpen.org\n"
source_yaml_url: https://artifacts.apis.io/alpen-org/ai-preferences/alpen-org-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Alpen Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
