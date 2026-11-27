---
claim_count: 2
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://www.contents.com
  train_ai:
    stance: allowed
    text: may be used by Contents.ai even after the performance of the Services in order to create, modify and/or supplement its database and information base as necessary, preparatory or even just useful for the sake of use of artificial intelligence or automatic content generation technologies and software.
  train_genai:
    stance: conditional
    text: such Information shall be used on an aggregate basis and by sector of reference, without indication of the Client’s names or distinctive marks.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Contents.com
provenance_date: '2026-11-09'
provider_name: Contents.com
provider_slug: contentsdotcom
slug: contentsdotcom-ai-preferences
source_date: '2026-11-09'
source_filename: contentsdotcom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.contents.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Contents.com\naid: contentsdotcom\nurl: https://www.contents.com/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: may be used by Contents.ai even after the performance of the Services in order to create, modify and/or\n    supplement its database and information base as necessary, preparatory or even just useful for the sake of use\n    of artificial intelligence or automatic content generation technologies and software.\ntrain_genai:\n  stance: conditional\n  text: such Information shall be used on an aggregate basis and by sector of reference, without indication of the\n\
  \    Client’s names or distinctive marks.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.contents.com\n"
source_yaml_url: https://artifacts.apis.io/contentsdotcom/ai-preferences/contentsdotcom-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Contents.com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Content
- Content Creation
- Generative AI
- Marketing
- Localization
- Translation
- Enterprise
- SEO
---
