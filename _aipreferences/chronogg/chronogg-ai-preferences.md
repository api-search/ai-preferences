---
api_specs:
- filename: chronogg-attributions-api-openapi.yml
  format: yaml
  label: Chronogg Attributions API
  slug: chronogg-attributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-attributions-api-openapi.yml
- filename: chronogg-bounties-api-openapi.yml
  format: yaml
  label: Chronogg Bounties API
  slug: chronogg-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-bounties-api-openapi.yml
- filename: chronogg-chronogg-api-api-openapi.yml
  format: yaml
  label: Chronogg Chronogg API
  slug: chronogg-chronogg-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-chronogg-api-api-openapi.yml
- filename: chronogg-code-api-openapi.yml
  format: yaml
  label: Chronogg Code API
  slug: chronogg-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-code-api-openapi.yml
- filename: chronogg-complete-reward-api-openapi.yml
  format: yaml
  label: Chronogg Complete Reward API
  slug: chronogg-complete-reward-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-complete-reward-api-openapi.yml
- filename: chronogg-event-api-openapi.yml
  format: yaml
  label: Chronogg Event API
  slug: chronogg-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-event-api-openapi.yml
- filename: chronogg-manage-api-openapi.yml
  format: yaml
  label: Chronogg Manage API
  slug: chronogg-manage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-manage-api-openapi.yml
- filename: chronogg-member-api-openapi.yml
  format: yaml
  label: Chronogg Member API
  slug: chronogg-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-member-api-openapi.yml
- filename: chronogg-player-api-openapi.yml
  format: yaml
  label: Chronogg Player API
  slug: chronogg-player-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-player-api-openapi.yml
- filename: chronogg-rewards-api-openapi.yml
  format: yaml
  label: Chronogg Rewards API
  slug: chronogg-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-rewards-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: not to input, upload, or otherwise provide any Service Content to any AI System
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.nexus.gg
  train_ai:
    stance: prohibited
    text: to train, develop, test, improve, or otherwise enhance any artificial intelligence system, model, or technology that is capable of generating content
  train_genai:
    stance: prohibited
    text: to train, develop, test, improve, or otherwise enhance any artificial intelligence system, model, or technology that is capable of generating content
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chronogg
provenance_date: '2026-11-09'
provider_name: Chronogg
provider_slug: chronogg
slug: chronogg-ai-preferences
source_date: '2026-11-09'
source_filename: chronogg-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nexus.gg/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chronogg\naid: chronogg\nurl: https://www.nexus.gg/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: to train, develop, test, improve, or otherwise enhance any artificial intelligence system, model, or technology\n    that is capable of generating content\ntrain_genai:\n  stance: prohibited\n  text: to train, develop, test, improve, or otherwise enhance any artificial intelligence system, model, or technology\n    that is capable of generating content\nai_use:\n  stance: prohibited\n  text: not to input, upload, or otherwise provide any Service Content\
  \ to any AI System\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nexus.gg\n"
source_yaml_url: https://artifacts.apis.io/chronogg/ai-preferences/chronogg-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Chronogg's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
