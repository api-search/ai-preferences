---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any unauthorized automated process or service to access and/or use the Products
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Use of Spark is optional and subject to the Supplemental AI Terms
  signals:
    ai_txt_url: http://striderintel.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: http://striderintel.com/llms.txt
    x-probed: https://www.striderintel.com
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
name: Strider
provenance_date: '2026-11-10'
provider_name: Strider
provider_slug: strider
slug: strider-ai-preferences
source_date: '2026-11-10'
source_filename: strider-ai-preferences.yml
source_heading: AI Preferences
source_page: http://striderintel.com/company/strider-terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Strider\naid: strider\nurl: http://striderintel.com/company/strider-terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Use of Spark is optional and subject to the Supplemental AI Terms\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any unauthorized automated process or service to access and/or use the Products\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ http://striderintel.com/ai.txt\n  llms_txt_url: http://striderintel.com/llms.txt\n  x-probed: https://www.striderintel.com\n"
source_yaml_url: https://artifacts.apis.io/strider/ai-preferences/strider-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Strider's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Strategic Intelligence
- Threat Intelligence
- Risk Management
- Security
- Supply Chain
- Due Diligence
- Open Source Intelligence
- Artificial Intelligence
- Geopolitical Risk
---
