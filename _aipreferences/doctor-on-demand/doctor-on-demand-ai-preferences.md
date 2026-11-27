---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Launch or use any automated system, including without limitation, “robots,” “spiders,” or “offline readers,” that access the Sites
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: To provide specific features within our application, we utilize third-party Large Language Models (“AI Providers”)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://doctorondemand.com/llms.txt
    x-probed: https://doctorondemand.com
  train_ai:
    stance: prohibited
    text: We explicitly prohibit our AI Providers from using your data to improve their services.
  train_genai:
    stance: prohibited
    text: Your Input Data and the generated outputs are never used to train, fine-tune, or otherwise improve the AI Providers’ foundational machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Doctor on Demand
provenance_date: '2026-11-09'
provider_name: Doctor on Demand
provider_slug: doctor-on-demand
slug: doctor-on-demand-ai-preferences
source_date: '2026-11-09'
source_filename: doctor-on-demand-ai-preferences.yml
source_heading: AI Preferences
source_page: https://includedhealth.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Doctor on Demand\naid: doctor-on-demand\nurl: https://includedhealth.com/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We explicitly prohibit our AI Providers from using your data to improve their services.\ntrain_genai:\n  stance: prohibited\n  text: Your Input Data and the generated outputs are never used to train, fine-tune, or otherwise improve the AI\n    Providers’ foundational machine learning models.\nai_use:\n  stance: allowed\n  text: To provide specific features within our application, we utilize third-party Large Language Models (“AI Providers”)\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Launch or use any automated system, including without limitation, “robots,” “spiders,” or “offline readers,”\n    that access the Sites\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://doctorondemand.com/llms.txt\n  x-probed: https://doctorondemand.com\n"
source_yaml_url: https://artifacts.apis.io/doctor-on-demand/ai-preferences/doctor-on-demand-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Doctor on Demand's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Telehealth
- Healthcare
- Digital Health
- Mental Health
- Virtual Care
---
