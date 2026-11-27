---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: uses manual or automated software, devices, or other processes to “crawl” or “spider” any page of the Site or App or other aspects of the Service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Although we reserve the right to monitor User Content, including through the use of artificial intelligence technologies, we have no obligation to monitor the Service or any User Content.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.workithealth.com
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
name: Workit Health
provenance_date: '2026-11-10'
provider_name: Workit Health
provider_slug: workit-health
slug: workit-health-ai-preferences
source_date: '2026-11-10'
source_filename: workit-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.workithealth.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Workit Health\naid: workit-health\nurl: https://www.workithealth.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Although we reserve the right to monitor User Content, including through the use of artificial intelligence\n    technologies, we have no obligation to monitor the Service or any User Content.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: uses manual or automated software, devices, or other processes\
  \ to “crawl” or “spider” any page of the Site\n    or App or other aspects of the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.workithealth.com\n"
source_yaml_url: https://artifacts.apis.io/workit-health/ai-preferences/workit-health-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Workit Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Healthcare
- Telehealth
- Addiction Treatment
- Behavioral Health
- Digital Health
---
