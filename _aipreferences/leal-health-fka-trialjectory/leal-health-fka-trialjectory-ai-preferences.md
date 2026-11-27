---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to access the Services in a manner that sends more request messages to the Company servers than a human can reasonably produce in the same period of time
  agent_onboarding:
    stance: prohibited
    text: Representatives from life sciences and insurance companies are prohibited from creating accounts or registering for the Service.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://leal.health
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
name: Leal Health (fka TrialJectory)
provenance_date: '2026-11-09'
provider_name: Leal Health (fka TrialJectory)
provider_slug: leal-health-fka-trialjectory
slug: leal-health-fka-trialjectory-ai-preferences
source_date: '2026-11-09'
source_filename: leal-health-fka-trialjectory-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.leal.health/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Leal Health (fka TrialJectory)\naid: leal-health-fka-trialjectory\nurl: https://www.leal.health/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Representatives from life sciences and insurance companies are prohibited from creating accounts or registering\n    for the Service.\nagent_actions:\n  stance: prohibited\n  text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to\n    access\
  \ the Services in a manner that sends more request messages to the Company servers than a human can reasonably\n    produce in the same period of time\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://leal.health\n"
source_yaml_url: https://artifacts.apis.io/leal-health-fka-trialjectory/ai-preferences/leal-health-fka-trialjectory-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Leal Health (fka TrialJectory)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Oncology
- Clinical Trials
- Patient Matching
- Artificial Intelligence
- Life Sciences
- Pharmaceuticals
- Decision Support
---
