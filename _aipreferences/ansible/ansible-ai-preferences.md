---
api_specs:
- filename: ansible-auth-api-openapi.yml
  format: yaml
  label: Ansible Auth API
  slug: ansible-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-auth-api-openapi.yml
- filename: ansible-credentials-api-openapi.yml
  format: yaml
  label: Ansible Credentials API
  slug: ansible-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-credentials-api-openapi.yml
- filename: ansible-hosts-api-openapi.yml
  format: yaml
  label: Ansible Hosts API
  slug: ansible-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-hosts-api-openapi.yml
- filename: ansible-inventories-api-openapi.yml
  format: yaml
  label: Ansible Inventories API
  slug: ansible-inventories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-inventories-api-openapi.yml
- filename: ansible-job-templates-api-openapi.yml
  format: yaml
  label: Ansible Job Templates API
  slug: ansible-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-job-templates-api-openapi.yml
- filename: ansible-jobs-api-openapi.yml
  format: yaml
  label: Ansible Jobs API
  slug: ansible-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-jobs-api-openapi.yml
- filename: ansible-organizations-api-openapi.yml
  format: yaml
  label: Ansible Organizations API
  slug: ansible-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-organizations-api-openapi.yml
- filename: ansible-projects-api-openapi.yml
  format: yaml
  label: Ansible Projects API
  slug: ansible-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-projects-api-openapi.yml
- filename: ansible-schedules-api-openapi.yml
  format: yaml
  label: Ansible Schedules API
  slug: ansible-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-schedules-api-openapi.yml
- filename: ansible-users-api-openapi.yml
  format: yaml
  label: Ansible Users API
  slug: ansible-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-users-api-openapi.yml
- filename: ansible-workflow-job-templates-api-openapi.yml
  format: yaml
  label: Ansible Workflow Job Templates API
  slug: ansible-workflow-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-workflow-job-templates-api-openapi.yml
- filename: ansible-workflow-jobs-api-openapi.yml
  format: yaml
  label: Ansible Workflow Jobs API
  slug: ansible-workflow-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-workflow-jobs-api-openapi.yml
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://ansible.com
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
name: Ansible
provenance_date: '2026-11-09'
provider_name: Ansible
provider_slug: ansible
slug: ansible-ai-preferences
source_date: '2026-11-09'
source_filename: ansible-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.redhat.com/en/about/terms-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ansible\naid: ansible\nurl: https://www.redhat.com/en/about/terms-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: By sharing Your Content on the Ansible Galaxy Site, Your Content may be used as training data for machine\n    learning models that provide content suggestions in response to user prompts or input in an editor or other\n    application.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: e) generates or facilitates sending unsolicited\
  \ email or deploys any robot, spider, or site/search retrieval\n    application;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ansible.com\n"
source_yaml_url: https://artifacts.apis.io/ansible/ai-preferences/ansible-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Ansible's own page on 2026-11-09.
synthetic: false
tags:
- Ansible
- Automation
- Configuration Management
- DevOps
- Infrastructure as Code
- Open Source
- Orchestration
- Red Hat
---
