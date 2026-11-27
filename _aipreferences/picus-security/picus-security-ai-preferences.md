---
api_specs:
- filename: picus-security-activity-logs-api-openapi.yml
  format: yaml
  label: Picus Security Activity Logs API
  slug: picus-security-activity-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-activity-logs-api-openapi.yml
- filename: picus-security-agents-api-openapi.yml
  format: yaml
  label: Picus Security Agents API
  slug: picus-security-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-agents-api-openapi.yml
- filename: picus-security-authentication-api-openapi.yml
  format: yaml
  label: Picus Security Authentication API
  slug: picus-security-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-authentication-api-openapi.yml
- filename: picus-security-instances-api-openapi.yml
  format: yaml
  label: Picus Security Instances API
  slug: picus-security-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-instances-api-openapi.yml
- filename: picus-security-integrations-api-openapi.yml
  format: yaml
  label: Picus Security Integrations API
  slug: picus-security-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-integrations-api-openapi.yml
- filename: picus-security-mitigation-api-openapi.yml
  format: yaml
  label: Picus Security Mitigation API
  slug: picus-security-mitigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-mitigation-api-openapi.yml
- filename: picus-security-simulation-latest-result-api-openapi.yml
  format: yaml
  label: Picus Security Simulation Latest Result API
  slug: picus-security-simulation-latest-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-simulation-latest-result-api-openapi.yml
- filename: picus-security-simulation-result-api-openapi.yml
  format: yaml
  label: Picus Security Simulation Result API
  slug: picus-security-simulation-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-simulation-result-api-openapi.yml
- filename: picus-security-simulation-result-reports-api-openapi.yml
  format: yaml
  label: Picus Security Simulation Result Reports API
  slug: picus-security-simulation-result-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-simulation-result-reports-api-openapi.yml
- filename: picus-security-simulations-api-openapi.yml
  format: yaml
  label: Picus Security Simulations API
  slug: picus-security-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-simulations-api-openapi.yml
- filename: picus-security-summary-api-openapi.yml
  format: yaml
  label: Picus Security Summary API
  slug: picus-security-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-summary-api-openapi.yml
- filename: picus-security-templates-api-openapi.yml
  format: yaml
  label: Picus Security Templates API
  slug: picus-security-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-templates-api-openapi.yml
- filename: picus-security-threats-api-openapi.yml
  format: yaml
  label: Picus Security Threats API
  slug: picus-security-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-threats-api-openapi.yml
- filename: picus-security-users-api-openapi.yml
  format: yaml
  label: Picus Security Users API
  slug: picus-security-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picus-security/openapi/picus-security-users-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use, launch, develop, or distribute any automated system, including without limitation, any spider, robot, cheat utility, scraper, or offline reader that accesses the Site
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://picussecurity.com/hubfs/llms.txt
    x-probed: https://www.picussecurity.com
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
name: Picus Security
provenance_date: '2026-11-10'
provider_name: Picus Security
provider_slug: picus-security
slug: picus-security-ai-preferences
source_date: '2026-11-10'
source_filename: picus-security-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.picussecurity.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Picus Security\naid: picus-security\nurl: https://www.picussecurity.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: use, launch, develop, or distribute any automated system, including without limitation, any spider, robot,\n    cheat utility, scraper, or offline reader that accesses the Site\nagent_purchases:\n  stance: prohibited\n\
  \  text: Use a buying agent or purchasing agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://picussecurity.com/hubfs/llms.txt\n  x-probed: https://www.picussecurity.com\n"
source_yaml_url: https://artifacts.apis.io/picus-security/ai-preferences/picus-security-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Picus Security's own page on 2026-11-10.
synthetic: false
tags:
- Cybersecurity
- Security Validation
- Breach and Attack Simulation
- Adversarial Exposure Validation
- Continuous Threat Exposure Management
- Penetration Testing
- Threat Intelligence
- mitre-attack
- Detection Engineering
- Security Operations
---
