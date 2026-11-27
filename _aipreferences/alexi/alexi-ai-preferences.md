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
    llms_txt_url: https://www.alexi.com/llms.txt
    x-probed: https://www.alexi.com
  train_ai:
    stance: conditional
    text: means any GenAI model that has been trained or fine-tuned using Customer Data.
  train_genai:
    stance: conditional
    text: means any GenAI model that has been trained or fine-tuned using Customer Data.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Alexi
provenance_date: '2026-11-09'
provider_name: Alexi
provider_slug: alexi
slug: alexi-ai-preferences
source_date: '2026-11-09'
source_filename: alexi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.alexi.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alexi\naid: alexi\nurl: https://www.alexi.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: means any GenAI model that has been trained or fine-tuned using Customer Data.\ntrain_genai:\n  stance: conditional\n  text: means any GenAI model that has been trained or fine-tuned using Customer Data.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.alexi.com/llms.txt\n  x-probed: https://www.alexi.com\n"
source_yaml_url: https://artifacts.apis.io/alexi/ai-preferences/alexi-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Alexi's own page on 2026-11-09.
synthetic: false
tags:
- Legal
- Legal Tech
- Legal AI
- Litigation
- Legal Research
- Brief Drafting
- Law Firms
- Document Drafting
- RAG
- AI Agents
- Private AI
- Single Tenant
- Knowledge Management
- Canada
- Toronto
---
