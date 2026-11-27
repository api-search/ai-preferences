---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated collection mechanism or any manual process to monitor or copy the web pages comprising the Site or the Site Content without the prior written permission of Applause
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Applause may use certain third-party tools or software, including but not limited to, artificial intelligence and/or generative AI
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.applause.com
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
name: Applause
provenance_date: '2026-11-09'
provider_name: Applause
provider_slug: applause
slug: applause-ai-preferences
source_date: '2026-11-09'
source_filename: applause-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.applause.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Applause\naid: applause\nurl: https://www.applause.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Applause may use certain third-party tools or software, including but not limited to, artificial intelligence\n    and/or generative AI\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated collection mechanism or any manual process to monitor or copy the web pages comprising\n    the Site or the Site\
  \ Content without the prior written permission of Applause\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.applause.com\n"
source_yaml_url: https://artifacts.apis.io/applause/ai-preferences/applause-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Applause's own page on 2026-11-09.
synthetic: false
tags:
- Software Testing
- Crowdtesting
- AI Testing
- Functional Testing
- Accessibility Testing
- Payment Testing
- Localization
- Security Testing
---
