---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (d) reverse engineer, decompile, disassemble or seek to access the source code or non-public APIs to the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer’s use of Amazon Translate and Amazon Bedrock (e.g., Anthropic “ Claude ”) is subject to the AWS Service Terms (https://aws.amazon.com/service-terms/) and Anthropic’s Usage Policy
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.alertmedia.com/llms.txt
    x-probed: https://www.alertmedia.com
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
name: AlertMedia
provenance_date: '2026-11-09'
provider_name: AlertMedia
provider_slug: alertmedia
slug: alertmedia-ai-preferences
source_date: '2026-11-09'
source_filename: alertmedia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.alertmedia.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AlertMedia\naid: alertmedia\nurl: https://www.alertmedia.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer’s use of Amazon Translate and Amazon Bedrock (e.g., Anthropic “ Claude ”) is subject to the AWS\n    Service Terms (https://aws.amazon.com/service-terms/) and Anthropic’s Usage Policy\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (d) reverse engineer, decompile, disassemble or seek to access the source\
  \ code or non-public APIs to the\n    Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.alertmedia.com/llms.txt\n  x-probed: https://www.alertmedia.com\n"
source_yaml_url: https://artifacts.apis.io/alertmedia/ai-preferences/alertmedia-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AlertMedia's own page on 2026-11-09.
synthetic: false
tags:
- Mass Notification
- Threat Intelligence
- Travel Risk Management
- Employee Safety Monitoring
- Incident Response
- Social Intelligence
- Risk Intelligence Platform
---
