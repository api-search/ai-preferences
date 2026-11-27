---
api_specs:
- filename: bangermail-com-forms-api-openapi.yml
  format: yaml
  label: BangerMail Inc. Forms API
  slug: bangermail-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bangermail-com/openapi/bangermail-com-forms-api-openapi.yml
- filename: bangermail-com-workspaces-api-openapi.yml
  format: yaml
  label: BangerMail Inc. Workspaces API
  slug: bangermail-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bangermail-com/openapi/bangermail-com-workspaces-api-openapi.yml
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Banger lets you require human approval for certain actions. Some actions always require it.
  agent_onboarding:
    stance: allowed
    text: By creating an account, connecting an agent, or otherwise using Banger, you agree to these Terms
  agent_purchases:
    stance: allowed
    text: Anything an agent does with a connection or key you authorized, including drafting, sending, replying, importing contacts, changing domain or DNS settings, or buying a plan, is treated as your action.
  ai_use:
    stance: allowed
    text: Some Banger features use AI models, for example to design emails, suggest labels, triage incoming mail, map imported contacts, or translate content.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bangermail.com/llms.txt
    x-probed: https://bangermail.com
  train_ai:
    stance: prohibited
    text: Banger does not use your Customer Content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BangerMail Inc.
provenance_date: '2026-11-09'
provider_name: BangerMail Inc.
provider_slug: bangermail-com
slug: bangermail-com-ai-preferences
source_date: '2026-11-09'
source_filename: bangermail-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bangermail.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BangerMail Inc.\naid: bangermail-com\nurl: https://bangermail.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Banger does not use your Customer Content to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Some Banger features use AI models, for example to design emails, suggest labels, triage incoming mail,\n    map imported contacts, or translate content.\nagent_onboarding:\n  stance: allowed\n  text: By creating an account, connecting an agent, or otherwise using Banger, you agree to these Terms\nagent_actions:\n  stance:\
  \ conditional\n  text: Banger lets you require human approval for certain actions. Some actions always require it.\nagent_purchases:\n  stance: allowed\n  text: Anything an agent does with a connection or key you authorized, including drafting, sending, replying, importing\n    contacts, changing domain or DNS settings, or buying a plan, is treated as your action.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bangermail.com/llms.txt\n  x-probed: https://bangermail.com\n"
source_yaml_url: https://artifacts.apis.io/bangermail-com/ai-preferences/bangermail-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 5 quoted statements, read from BangerMail Inc.'s own page on 2026-11-09.
synthetic: false
tags:
- Email Marketing
- Artificial Intelligence
- Automation
- Software-as-a-Service
- Marketing
---
