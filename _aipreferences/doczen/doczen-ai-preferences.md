---
claim_count: 3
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
    stance: conditional
    text: PII may be shared with trusted subprocessors (e.g., cloud hosting providers, OCR/AI API providers) strictly for the purpose of delivering the Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.doczen.com/llms.txt
    x-probed: https://www.doczen.com
  train_ai:
    stance: conditional
    text: PII is not used to train third-party large language models (LLMs) or for any purposes other than delivering the Services.
  train_genai:
    stance: conditional
    text: PII is not used to train third-party large language models (LLMs) or for any purposes other than delivering the Services.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Doczen
provenance_date: '2026-11-09'
provider_name: Doczen
provider_slug: doczen
slug: doczen-ai-preferences
source_date: '2026-11-09'
source_filename: doczen-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.doczen.com/eula
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Doczen\naid: doczen\nurl: https://www.doczen.com/eula\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: PII is not used to train third-party large language models (LLMs) or for any purposes other than delivering\n    the Services.\ntrain_genai:\n  stance: conditional\n  text: PII is not used to train third-party large language models (LLMs) or for any purposes other than delivering\n    the Services.\nai_use:\n  stance: conditional\n  text: PII may be shared with trusted subprocessors (e.g., cloud hosting providers, OCR/AI API providers) strictly\n    for the purpose of delivering the Services\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.doczen.com/llms.txt\n  x-probed: https://www.doczen.com\n"
source_yaml_url: https://artifacts.apis.io/doczen/ai-preferences/doczen-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Doczen's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Transformation
- Enterprise Software
- Software-as-a-Service
- AI Agents
- Digital Transformation
- Business Intelligence
---
