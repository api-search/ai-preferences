---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'Use bots or other automated methods to: access the ACP Services, the Koda Health Platform and/or any of the other Koda Health Services'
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
    llms_txt_url: null
    x-probed: https://www.kodahealthcare.com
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
name: Koda Health
provenance_date: '2026-11-09'
provider_name: Koda Health
provider_slug: koda-health
slug: koda-health-ai-preferences
source_date: '2026-11-09'
source_filename: koda-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kodahealthcare.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Koda Health\naid: koda-health\nurl: https://www.kodahealthcare.com/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'Use bots or other automated methods to: access the ACP Services, the Koda Health Platform and/or any of\n    the other Koda Health Services'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.kodahealthcare.com\n"
source_yaml_url: https://artifacts.apis.io/koda-health/ai-preferences/koda-health-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Koda Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Digital Health
- Advance Care Planning
- Serious Illness Care
- Chronic Kidney Disease
- Patient Engagement
- Clinical Decision Support
- EMR Integration
- FHIR
- Interoperability
- HIPAA
- Value-Based Care
---
