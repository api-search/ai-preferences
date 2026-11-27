---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: bypass or breach any security device or protection used by the Services or Provider Materials or access or use the Services or Provider Materials other than by an Authorized User through the use of its then valid Access Credentials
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
    llms_txt_url: null
    x-probed: https://allstacks.com
  train_ai:
    stance: conditional
    text: improve (“train”) its artificial intelligence algorithms and machine learning models associated with the SaaS Software
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Allstacks
provenance_date: '2026-11-09'
provider_name: Allstacks
provider_slug: allstacks
slug: allstacks-ai-preferences
source_date: '2026-11-09'
source_filename: allstacks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.allstacks.com/legal/software-as-a-service-saas-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Allstacks\naid: allstacks\nurl: https://www.allstacks.com/legal/software-as-a-service-saas-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: improve (“train”) its artificial intelligence algorithms and machine learning models associated with the\n    SaaS Software\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: bypass or breach any security device or protection used by the Services or Provider Materials or access\n    or use the Services\
  \ or Provider Materials other than by an Authorized User through the use of its then valid\n    Access Credentials\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://allstacks.com\n"
source_yaml_url: https://artifacts.apis.io/allstacks/ai-preferences/allstacks-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Allstacks's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software Engineering Intelligence
- Value Stream Management
- Developer Productivity
- DevOps
- Analytics
- AI Agents
---
