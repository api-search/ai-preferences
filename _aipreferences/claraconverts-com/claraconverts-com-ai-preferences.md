---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The fetch identifies as ClaraConvertsBot , honours robots.txt , and respects an explicit opt-out list site owners can join by emailing opt-out@claraconverts.com .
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
    content_signals: true
    llms_txt_url: https://claraconverts.com/llms.txt
    x-probed: https://claraconverts.com
  train_ai:
    stance: prohibited
    text: We don't republish the source content, train models on it, or share it with third parties.
  train_genai:
    stance: prohibited
    text: You may not commercialise, republish at scale, or use bot outputs to train another model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ClaraConverts
provenance_date: '2026-11-09'
provider_name: ClaraConverts
provider_slug: claraconverts-com
slug: claraconverts-com-ai-preferences
source_date: '2026-11-09'
source_filename: claraconverts-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://claraconverts.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ClaraConverts\naid: claraconverts-com\nurl: https://claraconverts.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't republish the source content, train models on it, or share it with third parties.\ntrain_genai:\n  stance: prohibited\n  text: You may not commercialise, republish at scale, or use bot outputs to train another model.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The fetch identifies as ClaraConvertsBot , honours robots.txt , and respects an explicit opt-out list\
  \ site\n    owners can join by emailing opt-out@claraconverts.com .\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://claraconverts.com/llms.txt\n  x-probed: https://claraconverts.com\n"
source_yaml_url: https://artifacts.apis.io/claraconverts-com/ai-preferences/claraconverts-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from ClaraConverts's own page on 2026-11-09.
synthetic: false
tags:
- AI Chatbot
- Lead Capture
- Appointment Booking
- Ecommerce Checkout
- CRM Integration
- Web agency tools
---
