---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use bots or scrapers, or interfere with the site or its infrastructure.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: What you say is sent to third-party AI providers with their own content policies, and one of them may refuse to process something.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://nailedit.ai/llms.txt
    x-probed: https://nailedit.ai
  train_ai:
    stance: conditional
    text: By using either mode you grant us a limited license to send your answers to the AI providers listed on /privacy so they can be transcribed, asked about and scored, and to store the transcript and report so the page can show them to you, compare your next attempt against this one, and improve the questions and the scoring.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nailedit
provenance_date: '2026-11-10'
provider_name: Nailedit
provider_slug: nailedit
slug: nailedit-ai-preferences
source_date: '2026-11-10'
source_filename: nailedit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nailedit.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nailedit\naid: nailedit\nurl: https://nailedit.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: By using either mode you grant us a limited license to send your answers to the AI providers listed on /privacy\n    so they can be transcribed, asked about and scored, and to store the transcript and report so the page can show\n    them to you, compare your next attempt against this one, and improve the questions and the scoring.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: What you say is sent to third-party AI providers with their own\
  \ content policies, and one of them may refuse\n    to process something.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use bots or scrapers, or interfere with the site or its infrastructure.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://nailedit.ai/llms.txt\n  x-probed: https://nailedit.ai\n"
source_yaml_url: https://artifacts.apis.io/nailedit/ai-preferences/nailedit-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Nailedit's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Interview
- Mock
- Careers
---
