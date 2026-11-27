---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretences
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://attentive.ai
  train_ai:
    stance: conditional
    text: Attentive may use data submitted to or generated through the SP&D, including usage data and Customer-provided materials, in anonymized and aggregated form to develop, train, test, and improve its products, services, algorithms, and machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Attentive.ai
provenance_date: '2026-11-09'
provider_name: Attentive.ai
provider_slug: attentiveai
slug: attentiveai-ai-preferences
source_date: '2026-11-09'
source_filename: attentiveai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://attentive.ai/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Attentive.ai\naid: attentiveai\nurl: https://attentive.ai/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Attentive may use data submitted to or generated through the SP&D, including usage data and Customer-provided\n    materials, in anonymized and aggregated form to develop, train, test, and improve its products, services, algorithms,\n    and machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false\
  \ pretences\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://attentive.ai\n"
source_yaml_url: https://artifacts.apis.io/attentiveai/ai-preferences/attentiveai-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Attentive.ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Construction
- Geospatial
- Artificial Intelligence
- Takeoff Software
- Estimating
- Landscaping
- BIM
---
