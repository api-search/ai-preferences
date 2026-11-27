---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated system (other than any functionalities of the Services), including without limitation “robots,” “spiders,” “offline readers,” etc., to access the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: For certain services, Model ML may employ Artificial Intelligence (AI) or other similar technologies, which may include the processing of user data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://modelml.com/llms.txt
    x-probed: https://www.modelml.com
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
name: Model ML
provenance_date: '2026-11-10'
provider_name: Model ML
provider_slug: model-ml
slug: model-ml-ai-preferences
source_date: '2026-11-10'
source_filename: model-ml-ai-preferences.yml
source_heading: AI Preferences
source_page: https://modelml.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Model ML\naid: model-ml\nurl: https://modelml.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: For certain services, Model ML may employ Artificial Intelligence (AI) or other similar technologies, which\n    may include the processing of user data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automated system (other than any functionalities of the Services), including without limitation\n    “robots,” “spiders,”\
  \ “offline readers,” etc., to access the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://modelml.com/llms.txt\n  x-probed: https://www.modelml.com\n"
source_yaml_url: https://artifacts.apis.io/model-ml/ai-preferences/model-ml-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Model ML's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Artificial Intelligence
- Financial Services
- AI Agents
- Investment Banking
- Enterprise
- Document Automation
---
