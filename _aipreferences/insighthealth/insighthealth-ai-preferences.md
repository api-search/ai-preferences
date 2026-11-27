---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: crawl, scrape, or use other automated means like “spiders” and “robots” to access or collect data from the Services or Content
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
    llms_txt_url: https://www.insighthealth.ai/llms.txt
    x-probed: https://insighthealth.ai
  train_ai:
    stance: conditional
    text: Insight may use and disclose De-Identified Data and Usage Data for any purpose not prohibited by law, including for Insight’s business and product improvement purposes.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Insight Health
provenance_date: '2026-11-09'
provider_name: Insight Health
provider_slug: insighthealth
slug: insighthealth-ai-preferences
source_date: '2026-11-09'
source_filename: insighthealth-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.insighthealth.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Insight Health\naid: insighthealth\nurl: https://www.insighthealth.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Insight may use and disclose De-Identified Data and Usage Data for any purpose not prohibited by law, including\n    for Insight’s business and product improvement purposes.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: crawl, scrape, or use other automated means like “spiders” and “robots” to access or collect\
  \ data from the\n    Services or Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.insighthealth.ai/llms.txt\n  x-probed: https://insighthealth.ai\n"
source_yaml_url: https://artifacts.apis.io/insighthealth/ai-preferences/insighthealth-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Insight Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Artificial Intelligence
- Clinical Documentation
- Voice Agents
- Electronic Health Records
- HIPAA
- FHIR
- Medical
- Patient Engagement
---
