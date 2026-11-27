---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site, or to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site (provided, however, that we conditionally grant to the operators of public search engines revocable permission to use spiders
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The Abode AI feature will remain dormant until an authorized administrator activates it from the Tenant admin page.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.abodehr.com/llms.txt
    x-probed: https://abodehr.com
  train_ai:
    stance: prohibited
    text: Abode does not use the customer data to train our AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Abode
provenance_date: '2026-11-09'
provider_name: Abode
provider_slug: abode
slug: abode-ai-preferences
source_date: '2026-11-09'
source_filename: abode-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.abodehr.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Abode\naid: abode\nurl: https://www.abodehr.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Abode does not use the customer data to train our AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The Abode AI feature will remain dormant until an authorized administrator activates it from the Tenant\n    admin page.\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: prohibited\n  text: use software or automated\
  \ agents or scripts to produce multiple accounts on the Site, or to generate automated\n    searches, requests, or queries to (or to strip, scrape, or mine data from) the Site (provided, however, that\n    we conditionally grant to the operators of public search engines revocable permission to use spiders\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.abodehr.com/llms.txt\n  x-probed: https://abodehr.com\n"
source_yaml_url: https://artifacts.apis.io/abode/ai-preferences/abode-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Abode's own page on 2026-11-09.
synthetic: false
tags:
- Early‑Career Recruiting
- Program Management
- Mentorship
- Leadership Development
- High-Volume Hiring
- Military Hiring
- Analytics
---
