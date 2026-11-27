---
api_specs:
- filename: rhel-advisories-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux Advisories API
  slug: rhel-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-advisories-api-openapi.yml
- filename: rhel-oval-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux OVAL API
  slug: rhel-oval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-oval-api-openapi.yml
- filename: rhel-subscriptions-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux Subscriptions API
  slug: rhel-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-subscriptions-api-openapi.yml
- filename: rhel-systems-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux Systems API
  slug: rhel-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-systems-api-openapi.yml
- filename: rhel-cves-api-openapi.yml
  format: yaml
  label: Red Hat Enterprise Linux CV Es API
  slug: rhel-cves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhel/openapi/rhel-cves-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: e) generates or facilitates sending unsolicited email or deploys any robot, spider, or site/search retrieval application;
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
    llms_txt_url: https://www.redhat.com/llms.txt
    x-probed: https://www.redhat.com
  train_ai:
    stance: conditional
    text: By sharing Your Content on the Ansible Galaxy Site, Your Content may be used as training data for machine learning models that provide content suggestions in response to user prompts or input in an editor or other application.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Red Hat Enterprise Linux
provenance_date: '2026-11-10'
provider_name: Red Hat Enterprise Linux
provider_slug: rhel
slug: rhel-ai-preferences
source_date: '2026-11-10'
source_filename: rhel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.redhat.com/en/about/terms-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Red Hat Enterprise Linux\naid: rhel\nurl: https://www.redhat.com/en/about/terms-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: By sharing Your Content on the Ansible Galaxy Site, Your Content may be used as training data for machine\n    learning models that provide content suggestions in response to user prompts or input in an editor or other\n    application.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: e) generates or facilitates sending\
  \ unsolicited email or deploys any robot, spider, or site/search retrieval\n    application;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.redhat.com/llms.txt\n  x-probed: https://www.redhat.com\n"
source_yaml_url: https://artifacts.apis.io/rhel/ai-preferences/rhel-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Red Hat Enterprise Linux's own page on 2026-11-10.
synthetic: false
tags:
- Automation
- Compliance
- Enterprise
- Linux
- Operating System
- Red Hat
- RHEL
- Security
- Subscription Management
- Vulnerability Management
---
