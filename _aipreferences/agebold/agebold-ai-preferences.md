---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to scrape or otherwise use automated means to access or gather information from the Service, and agree not to bypass any robot exclusion measures we may put into place.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Bold’s services include features powered by AI / ML — recommendations, content organization, and customer-support automation — as described in our Privacy Policy.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.agebold.com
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
name: Agebold
provenance_date: '2026-11-09'
provider_name: Agebold
provider_slug: agebold
slug: agebold-ai-preferences
source_date: '2026-11-09'
source_filename: agebold-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.agebold.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agebold\naid: agebold\nurl: https://www.agebold.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Bold’s services include features powered by AI / ML — recommendations, content organization, and customer-support\n    automation — as described in our Privacy Policy.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to scrape or otherwise use automated means to access or gather information from the Service,\n    and agree\
  \ not to bypass any robot exclusion measures we may put into place.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.agebold.com\n"
source_yaml_url: https://artifacts.apis.io/agebold/ai-preferences/agebold-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Agebold's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Digital Health
- Senior Care
- Medicare
- Fitness
- Wellness
- Telehealth
- Healthy Aging
- Fall Prevention
---
