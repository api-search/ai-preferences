---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “scrape,” “data mine,” “harvest” or otherwise aggregate, collect, or compile any data or other Site Content from the Site, whether manually or through automated means (unless approved in writing by us)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: access or use the Site, or process any data or other Site Content from the Site, using any artificial intelligence model, tool, or capability
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.coherehealth.com/llms.txt
    x-probed: https://www.coherehealth.com
  train_ai:
    stance: prohibited
    text: (h) access or use the Site, or process any data or other Site Content from the Site, using any artificial intelligence model, tool, or capability (including without limitation large language models and generative AI), or for the purpose of developing, training, or enhancing any artificial intelligence model, tool, or capability.
  train_genai:
    stance: prohibited
    text: (h) access or use the Site, or process any data or other Site Content from the Site, using any artificial intelligence model, tool, or capability (including without limitation large language models and generative AI)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cohere Health
provenance_date: '2026-11-09'
provider_name: Cohere Health
provider_slug: cohere-health
slug: cohere-health-ai-preferences
source_date: '2026-11-09'
source_filename: cohere-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.coherehealth.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cohere Health\naid: cohere-health\nurl: https://www.coherehealth.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (h) access or use the Site, or process any data or other Site Content from the Site, using any artificial\n    intelligence model, tool, or capability (including without limitation large language models and generative AI),\n    or for the purpose of developing, training, or enhancing any artificial intelligence model, tool, or capability.\ntrain_genai:\n  stance: prohibited\n  text: (h) access or use the Site, or process any data or other Site Content\
  \ from the Site, using any artificial\n    intelligence model, tool, or capability (including without limitation large language models and generative AI)\nai_use:\n  stance: prohibited\n  text: access or use the Site, or process any data or other Site Content from the Site, using any artificial intelligence\n    model, tool, or capability\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “scrape,” “data mine,” “harvest” or otherwise aggregate, collect, or compile any data or other Site Content\n    from the Site, whether manually or through automated means (unless approved in writing by us)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.coherehealth.com/llms.txt\n  x-probed: https://www.coherehealth.com\n"
source_yaml_url: https://artifacts.apis.io/cohere-health/ai-preferences/cohere-health-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Cohere Health's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- United States
- Prior Authorization
- Utilization Management
- Payers
- FHIR
- HL7
- Da Vinci
- SMART on FHIR
- Interoperability
---
