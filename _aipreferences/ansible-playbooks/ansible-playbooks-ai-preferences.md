---
api_specs:
- filename: ansible-playbooks-auth-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Auth API
  slug: ansible-playbooks-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-auth-api-openapi.yml
- filename: ansible-playbooks-credentials-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Credentials API
  slug: ansible-playbooks-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-credentials-api-openapi.yml
- filename: ansible-playbooks-hosts-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Hosts API
  slug: ansible-playbooks-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-hosts-api-openapi.yml
- filename: ansible-playbooks-inventories-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Inventories API
  slug: ansible-playbooks-inventories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-inventories-api-openapi.yml
- filename: ansible-playbooks-job-templates-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Job Templates API
  slug: ansible-playbooks-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-job-templates-api-openapi.yml
- filename: ansible-playbooks-jobs-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Jobs API
  slug: ansible-playbooks-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-jobs-api-openapi.yml
- filename: ansible-playbooks-organizations-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Organizations API
  slug: ansible-playbooks-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-organizations-api-openapi.yml
- filename: ansible-playbooks-projects-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Projects API
  slug: ansible-playbooks-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-projects-api-openapi.yml
- filename: ansible-playbooks-schedules-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Schedules API
  slug: ansible-playbooks-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-schedules-api-openapi.yml
- filename: ansible-playbooks-users-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Users API
  slug: ansible-playbooks-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-users-api-openapi.yml
- filename: ansible-playbooks-workflow-job-templates-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Workflow Job Templates API
  slug: ansible-playbooks-workflow-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-workflow-job-templates-api-openapi.yml
- filename: ansible-playbooks-workflow-jobs-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Workflow Jobs API
  slug: ansible-playbooks-workflow-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-workflow-jobs-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: e) generates or facilitates sending unsolicited email or deploys any robot, spider, or site/search retrieval application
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
name: Ansible Playbooks
provenance_date: '2026-11-09'
provider_name: Ansible Playbooks
provider_slug: ansible-playbooks
slug: ansible-playbooks-ai-preferences
source_date: '2026-11-09'
source_filename: ansible-playbooks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.redhat.com/en/about/terms-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ansible Playbooks\naid: ansible-playbooks\nurl: https://www.redhat.com/en/about/terms-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: By sharing Your Content on the Ansible Galaxy Site, Your Content may be used as training data for machine\n    learning models that provide content suggestions in response to user prompts or input in an editor or other\n    application.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: e) generates or facilitates\
  \ sending unsolicited email or deploys any robot, spider, or site/search retrieval\n    application\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ansible.com\n"
source_yaml_url: https://artifacts.apis.io/ansible-playbooks/ai-preferences/ansible-playbooks-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Ansible Playbooks's own page on 2026-11-09.
synthetic: false
tags:
- Ansible
- Automation
- Configuration Management
- DevOps
- Infrastructure as Code
- Orchestration
- Playbooks
---
