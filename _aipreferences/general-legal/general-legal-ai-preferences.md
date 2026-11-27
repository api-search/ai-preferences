---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: No Agent may access, use, or interact with the Site or any Services unless, at all times, it identifies itself and operates in strict accordance with the requirements in Section 6.3.
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: General Legal inputs information submitted through the Services, including through the Client Portal and the Chatbot, into AI Tools
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://general.legal/llms.txt
    x-probed: https://general.legal
  train_ai:
    stance: conditional
    text: General Legal and General Legal Inc. may also use information you submit before General Legal has accepted a representation to develop, train, test and improve AI Tools that they develop, operate or control
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: General Legal
provenance_date: '2026-11-09'
provider_name: General Legal
provider_slug: general-legal
slug: general-legal-ai-preferences
source_date: '2026-11-09'
source_filename: general-legal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://general.legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: General Legal\naid: general-legal\nurl: https://general.legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: General Legal and General Legal Inc. may also use information you submit before General Legal has accepted\n    a representation to develop, train, test and improve AI Tools that they develop, operate or control\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: General Legal inputs information submitted through the Services, including through the Client Portal and\n    the Chatbot, into AI Tools\nagent_onboarding:\n\
  \  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: conditional\n  text: No Agent may access, use, or interact with the Site or any Services unless, at all times, it identifies\n    itself and operates in strict accordance with the requirements in Section 6.3.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://general.legal/llms.txt\n  x-probed: https://general.legal\n"
source_yaml_url: https://artifacts.apis.io/general-legal/ai-preferences/general-legal-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from General Legal's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal
- Law Firms
- Legal Tech
- Contracts
- Contract Review
- Compliance
- Artificial Intelligence
- Startups
- Y Combinator
---
