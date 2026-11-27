---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Modifies, copies, scrapes or crawls, displays, distributes, publishes, licenses, sells, rents, leases, lends, transfers, or otherwise commercializes any materials or content on the Service;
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
    llms_txt_url: https://www.aline.co/llms.txt
    x-probed: https://aline.co
  train_ai:
    stance: prohibited
    text: Aline shall not use Inputs or Outputs to train AI Features.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aline
provenance_date: '2026-11-09'
provider_name: Aline
provider_slug: aline
slug: aline-ai-preferences
source_date: '2026-11-09'
source_filename: aline-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aline.co/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aline\naid: aline\nurl: https://www.aline.co/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Aline shall not use Inputs or Outputs to train AI Features.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Modifies, copies, scrapes or crawls, displays, distributes, publishes, licenses, sells, rents, leases, lends,\n    transfers, or otherwise commercializes any materials or content on the Service;\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.aline.co/llms.txt\n  x-probed: https://aline.co\n"
source_yaml_url: https://artifacts.apis.io/aline/ai-preferences/aline-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Aline's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal
- Legal Tech
- Legal AI
- Contract Lifecycle Management
- Contract Management
- E-Signature
- Artificial Intelligence
- Workflow Automation
---
