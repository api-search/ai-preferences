---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools to scrape, crawl, or extract data from the Site without our permission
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
    x-probed: https://framewisehealth.com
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
name: Framewise Health
provenance_date: '2026-11-09'
provider_name: Framewise Health
provider_slug: framewise-health
slug: framewise-health-ai-preferences
source_date: '2026-11-09'
source_filename: framewise-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.framewisehealth.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Framewise Health\naid: framewise-health\nurl: https://www.framewisehealth.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools to scrape, crawl, or extract data from the Site without our permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://framewisehealth.com\n"
source_yaml_url: https://artifacts.apis.io/framewise-health/ai-preferences/framewise-health-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Framewise Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Patient Engagement
- Patient Education
- FHIR
- EHR Integration
- Health Literacy
- Artificial Intelligence
- HIPAA
- SOC 2
---
