---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: nor use automated means to access, index, or replicate any part of it.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Uploaded media is analyzed by our AI agent only when you explicitly request analysis
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.arsaze.com/llms.txt
    x-probed: https://www.arsaze.com
  train_ai:
    stance: conditional
    text: Content you generate on Arsaze using our AI tools (AI-generated images, video, audio, and animation) may, after remaining in our inventory for more than three (3) days, be used by us to analyze, train, build, and improve Arsaze's own AI models.
  train_genai:
    stance: conditional
    text: Content you generate on Arsaze using our AI tools (AI-generated images, video, audio, and animation) may, after remaining in our inventory for more than three (3) days, be used by us to analyze, train, build, and improve Arsaze's own AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Arsaze
provenance_date: '2026-11-09'
provider_name: Arsaze
provider_slug: arsaze-com
slug: arsaze-com-ai-preferences
source_date: '2026-11-09'
source_filename: arsaze-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.arsaze.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arsaze\naid: arsaze-com\nurl: https://www.arsaze.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Content you generate on Arsaze using our AI tools (AI-generated images, video, audio, and animation) may,\n    after remaining in our inventory for more than three (3) days, be used by us to analyze, train, build, and improve\n    Arsaze's own AI models.\ntrain_genai:\n  stance: conditional\n  text: Content you generate on Arsaze using our AI tools (AI-generated images, video, audio, and animation) may,\n    after remaining in our inventory for more than three (3) days, be used by\
  \ us to analyze, train, build, and improve\n    Arsaze's own AI models.\nai_use:\n  stance: conditional\n  text: Uploaded media is analyzed by our AI agent only when you explicitly request analysis\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: nor use automated means to access, index, or replicate any part of it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.arsaze.com/llms.txt\n  x-probed: https://www.arsaze.com\n"
source_yaml_url: https://artifacts.apis.io/arsaze-com/ai-preferences/arsaze-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Arsaze's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Video Editing
- Automation
- Productivity
- Media
---
