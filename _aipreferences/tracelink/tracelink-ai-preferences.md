---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: TraceLink may at any time, and over any given period of time, limit the number of Calls you may send to the TraceLink network, or prohibit any application created by you from sending Calls to the TraceLink network, as TraceLink deems appropriate in its sole discretion.
  agent_onboarding:
    stance: prohibited
    text: You will NOT create any script or other automated tool that attempts to create multiple API Keys.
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
    x-probed: https://www.tracelink.com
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
name: TraceLink
provenance_date: '2026-11-10'
provider_name: TraceLink
provider_slug: tracelink
slug: tracelink-ai-preferences
source_date: '2026-11-10'
source_filename: tracelink-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tracelink.com/legal-and-trust/api-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TraceLink\naid: tracelink\nurl: https://www.tracelink.com/legal-and-trust/api-terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You will NOT create any script or other automated tool that attempts to create multiple API Keys.\nagent_actions:\n  stance: conditional\n  text: TraceLink may at any time, and over any given period of time, limit the number of Calls you may send to\n    the TraceLink network, or prohibit any application created\
  \ by you from sending Calls to the TraceLink network,\n    as TraceLink deems appropriate in its sole discretion.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.tracelink.com\n"
source_yaml_url: https://artifacts.apis.io/tracelink/ai-preferences/tracelink-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from TraceLink's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Supply Chain
- Pharmaceuticals
- Life Sciences
- Serialization
- Track and Trace
- Compliance
- Healthcare
- EPCIS
- Logistics
- B2B Integration
---
