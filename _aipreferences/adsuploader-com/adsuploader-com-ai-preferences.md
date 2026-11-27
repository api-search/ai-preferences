---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Agents can act without asking you each time, and ads they create can go live immediately unless set to paused.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You can use Ads Uploader through our command-line tool (CLI), our MCP server and our API, including with AI apps such as Claude, ChatGPT and Cursor.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://adsuploader.com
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
name: Ads Uploader
provenance_date: '2026-11-09'
provider_name: Ads Uploader
provider_slug: adsuploader-com
slug: adsuploader-com-ai-preferences
source_date: '2026-11-09'
source_filename: adsuploader-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://adsuploader.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ads Uploader\naid: adsuploader-com\nurl: https://adsuploader.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You can use Ads Uploader through our command-line tool (CLI), our MCP server and our API, including with\n    AI apps such as Claude, ChatGPT and Cursor.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Agents can act without asking you each time, and ads they create can go live immediately unless set to paused.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://adsuploader.com\n"
source_yaml_url: https://artifacts.apis.io/adsuploader-com/ai-preferences/adsuploader-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Ads Uploader's own page on 2026-11-09.
synthetic: false
tags:
- Meta Ads
- Automation
- Bulk Upload
- Creative Testing
- Marketing
---
