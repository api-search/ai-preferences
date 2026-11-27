---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Anything done with your API key or by an agent authorized through your account is done by you.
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
    llms_txt_url: https://captionpipe.com/llms.txt
    x-probed: https://captionpipe.com
  train_ai:
    stance: prohibited
    text: We do not publish your videos, we do not use them to train models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CaptionPipe
provenance_date: '2026-11-09'
provider_name: CaptionPipe
provider_slug: captionpipe-com
slug: captionpipe-com-ai-preferences
source_date: '2026-11-09'
source_filename: captionpipe-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://captionpipe.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CaptionPipe\naid: captionpipe-com\nurl: https://captionpipe.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not publish your videos, we do not use them to train models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Anything done with your API key or by an agent authorized through your account is done by you.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://captionpipe.com/llms.txt\n  x-probed: https://captionpipe.com\n"
source_yaml_url: https://artifacts.apis.io/captionpipe-com/ai-preferences/captionpipe-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from CaptionPipe's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Video
- Captions
- Subtitles
- Transcription
- MCP
- Automation
- AI Agents
---
