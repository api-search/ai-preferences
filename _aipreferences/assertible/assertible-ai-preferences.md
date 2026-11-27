---
api_specs:
- filename: assertible-triggers-api-openapi.yml
  format: yaml
  label: Assertible API
  slug: assertible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assertible/openapi/assertible-triggers-api-openapi.yml
- filename: assertible-deployments-api-openapi.yml
  format: yaml
  label: Assertible Deployments API
  slug: assertible-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assertible/openapi/assertible-deployments-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Systematically harvest data from the site, or programmatically register accounts on the site.
  agent_onboarding:
    stance: prohibited
    text: programmatically register accounts on the site.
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
    llms_txt_url: null
    x-probed: https://assertible.com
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
name: Assertible
provenance_date: '2026-11-09'
provider_name: Assertible
provider_slug: assertible
slug: assertible-ai-preferences
source_date: '2026-11-09'
source_filename: assertible-ai-preferences.yml
source_heading: AI Preferences
source_page: https://assertible.com/termsofservice
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Assertible\naid: assertible\nurl: https://assertible.com/termsofservice\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: programmatically register accounts on the site.\nagent_actions:\n  stance: prohibited\n  text: Systematically harvest data from the site, or programmatically register accounts on the site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://assertible.com\n"
source_yaml_url: https://artifacts.apis.io/assertible/ai-preferences/assertible-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Assertible's own page on 2026-11-09.
synthetic: false
tags:
- API Testing
- Monitoring
- Quality Assurance
- Testing
- CI/CD
- Developer Tools
---
