---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Many of our Services, including our Job Search, Job Alerts and matching features, use artificial intelligence (“AI”) and machine learning technologies to help improve the relevance of Job Ads displayed or sent to you
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://talent.com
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
name: Talent.com
provenance_date: '2026-11-10'
provider_name: Talent.com
provider_slug: talent-com
slug: talent-com-ai-preferences
source_date: '2026-11-10'
source_filename: talent-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.talent.com:443/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Talent.com\naid: talent-com\nurl: https://www.talent.com:443/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Many of our Services, including our Job Search, Job Alerts and matching features, use artificial intelligence\n    (“AI”) and machine learning technologies to help improve the relevance of Job Ads displayed or sent to you\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://talent.com\n"
source_yaml_url: https://artifacts.apis.io/talent-com/ai-preferences/talent-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Talent.com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Job Search
- Recruiting
- Employment
- Technology
---
