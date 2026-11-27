---
claim_count: 1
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
    stance: allowed
    text: The Company Service may include certain features and functionalities, such as document extraction and summarization, translation tools, chatbots, and document text generation, which are powered by certain artificial intelligence (“AI”) tools
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.caseblink.com/llms.txt
    x-probed: https://www.caseblink.com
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
name: CaseBlink
provenance_date: '2026-11-09'
provider_name: CaseBlink
provider_slug: caseblink
slug: caseblink-ai-preferences
source_date: '2026-11-09'
source_filename: caseblink-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.caseblink.com/service-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CaseBlink\naid: caseblink\nurl: https://www.caseblink.com/service-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Company Service may include certain features and functionalities, such as document extraction and summarization,\n    translation tools, chatbots, and document text generation, which are powered by certain artificial intelligence\n    (“AI”) tools\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.caseblink.com/llms.txt\n  x-probed: https://www.caseblink.com\n"
source_yaml_url: https://artifacts.apis.io/caseblink/ai-preferences/caseblink-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from CaseBlink's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Immigration
- Legal Tech
- Automation
---
