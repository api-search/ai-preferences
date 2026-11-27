---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated means to collect information or content from or otherwise access the Online Services, including, but not limited to, through the use of technical tools known as robots, spiders, or scrapers, without our prior permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Pega GenAI utilizes prompts inputted by you and/or an end user. To use Pega GenAI, you must ensure prompts are appropriate and do not violate the Acceptable Use Policy or these terms of use.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.pega.com/llms.txt
    x-probed: https://pega.com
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
name: Pega
provenance_date: '2026-11-10'
provider_name: Pega
provider_slug: pega
slug: pega-ai-preferences
source_date: '2026-11-10'
source_filename: pega-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pega.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pega\naid: pega\nurl: https://www.pega.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Pega GenAI utilizes prompts inputted by you and/or an end user. To use Pega GenAI, you must ensure prompts\n    are appropriate and do not violate the Acceptable Use Policy or these terms of use.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated means to collect information or content from or otherwise access the Online Services,\n \
  \   including, but not limited to, through the use of technical tools known as robots, spiders, or scrapers, without\n    our prior permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pega.com/llms.txt\n  x-probed: https://pega.com\n"
source_yaml_url: https://artifacts.apis.io/pega/ai-preferences/pega-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Pega's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Low-Code
- Business Process Management
- Workflow Automation
- CRM
- Decisioning
- Artificial Intelligence
- Enterprise
- Case Management
---
