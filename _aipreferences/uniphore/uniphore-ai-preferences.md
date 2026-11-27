---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://www.uniphore.com/llms.txt
    x-probed: https://www.uniphore.com
  train_ai:
    stance: conditional
    text: Uniphore will not use Customer Data to train or fine-tune foundation models made generally available to other customers without Customer’s prior written consent.
  train_genai:
    stance: conditional
    text: Uniphore will not use Customer Data to train or fine-tune foundation models made generally available to other customers without Customer’s prior written consent.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Uniphore
provenance_date: '2026-11-10'
provider_name: Uniphore
provider_slug: uniphore
slug: uniphore-ai-preferences
source_date: '2026-11-10'
source_filename: uniphore-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.uniphore.com/legal/msa/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Uniphore\naid: uniphore\nurl: https://www.uniphore.com/legal/msa/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Uniphore will not use Customer Data to train or fine-tune foundation models made generally available to\n    other customers without Customer’s prior written consent.\ntrain_genai:\n  stance: conditional\n  text: Uniphore will not use Customer Data to train or fine-tune foundation models made generally available to\n    other customers without Customer’s prior written consent.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.uniphore.com/llms.txt\n  x-probed: https://www.uniphore.com\n"
source_yaml_url: https://artifacts.apis.io/uniphore/ai-preferences/uniphore-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Uniphore's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Agents
- Conversational AI
- Customer Data Platform
- Contact Center
- Machine Learning
- LLM
- Enterprise Software
- Automation
- Customer Experience
- Knowledge Management
---
