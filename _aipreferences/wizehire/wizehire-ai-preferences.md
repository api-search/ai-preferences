---
api_specs:
- filename: wizehire-agent-api-openapi.yml
  format: yaml
  label: WizeHire Agent API
  slug: wizehire-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wizehire/openapi/wizehire-agent-api-openapi.yml
- filename: wizehire-candidates-api-openapi.yml
  format: yaml
  label: WizeHire Candidates API
  slug: wizehire-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wizehire/openapi/wizehire-candidates-api-openapi.yml
- filename: wizehire-health-api-openapi.yml
  format: yaml
  label: WizeHire Health API
  slug: wizehire-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wizehire/openapi/wizehire-health-api-openapi.yml
- filename: wizehire-interviews-api-openapi.yml
  format: yaml
  label: WizeHire Interviews API
  slug: wizehire-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wizehire/openapi/wizehire-interviews-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider or other automatic device, process or means to access the Software for any purpose
  agent_onboarding:
    stance: prohibited
    text: Create or access user accounts using any automated means or under false pretenses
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
    llms_txt_url: https://wizehire.com/llms.txt
    x-probed: https://wizehire.com
  train_ai:
    stance: allowed
    text: to create, test, train, improve, correct, protect, and inform software and algorithms, machine learning and product automation models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: WizeHire
provenance_date: '2026-11-10'
provider_name: WizeHire
provider_slug: wizehire
slug: wizehire-ai-preferences
source_date: '2026-11-10'
source_filename: wizehire-ai-preferences.yml
source_heading: AI Preferences
source_page: https://wizehire.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: WizeHire\naid: wizehire\nurl: https://wizehire.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: to create, test, train, improve, correct, protect, and inform software and algorithms, machine learning\n    and product automation models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Create or access user accounts using any automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider or other automatic device, process or means to access the Software\
  \ for any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://wizehire.com/llms.txt\n  x-probed: https://wizehire.com\n"
source_yaml_url: https://artifacts.apis.io/wizehire/ai-preferences/wizehire-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from WizeHire's own page on 2026-11-10.
synthetic: false
tags:
- Hiring
- Recruiting
- Applicant Tracking
- Human Resources
- Talent Assessment
- Small Business
- Artificial Intelligence
- Job Board
- Onboarding
---
