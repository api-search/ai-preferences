---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: To use any automated means, including bots, spiders, or scrapers, to access the Website or collect content from it;
  agent_onboarding:
    stance: prohibited
    text: You may not share your account credentials with any third party, create accounts using automated means, or create an account on behalf of another person without their explicit consent.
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
    x-probed: https://www.welldoc.com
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
name: Welldoc
provenance_date: '2026-11-10'
provider_name: Welldoc
provider_slug: welldoc
slug: welldoc-ai-preferences
source_date: '2026-11-10'
source_filename: welldoc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.welldoc.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Welldoc\naid: welldoc\nurl: https://www.welldoc.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You may not share your account credentials with any third party, create accounts using automated means,\n    or create an account on behalf of another person without their explicit consent.\nagent_actions:\n  stance: prohibited\n  text: To use any automated means, including bots, spiders, or scrapers, to access the Website or collect content\n\
  \    from it;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.welldoc.com\n"
source_yaml_url: https://artifacts.apis.io/welldoc/ai-preferences/welldoc-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Welldoc's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Digital Health
- Healthcare
- Chronic Care Management
- Diabetes
- Digital Therapeutics
- Cardiometabolic Health
- Artificial Intelligence
- Remote Patient Monitoring
- Medical Device Software
---
