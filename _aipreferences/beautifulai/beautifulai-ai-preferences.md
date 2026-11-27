---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any meta tags, "hidden text", robots, spiders, crawlers, or other tools, whether manual or automated, to collect, scrape, index, mine, republish, redistribute, transmit, sell, license or download the Beautiful.ai Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Platform enables the use of certain generative artificial intelligence (AI), large language models (LLMs), and other machine learning (ML) functionality (“AI Features”)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.beautiful.ai
  train_ai:
    stance: prohibited
    text: 'Customer agrees that it will not, and it will not permit any of its Authorized Users or other person to: (i) use the AI Features or any Output to develop, train, or improve any AI, LLMs, or ML models'
  train_genai:
    stance: prohibited
    text: (i) use the AI Features or any Output to develop, train, or improve any AI, LLMs, or ML models (separate from authorized use of the Platform under this Agreement)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: beautiful.ai
provenance_date: '2026-11-09'
provider_name: beautiful.ai
provider_slug: beautifulai
slug: beautifulai-ai-preferences
source_date: '2026-11-09'
source_filename: beautifulai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.beautiful.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: beautiful.ai\naid: beautifulai\nurl: https://www.beautiful.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'Customer agrees that it will not, and it will not permit any of its Authorized Users or other person to:\n    (i) use the AI Features or any Output to develop, train, or improve any AI, LLMs, or ML models'\ntrain_genai:\n  stance: prohibited\n  text: (i) use the AI Features or any Output to develop, train, or improve any AI, LLMs, or ML models (separate\n    from authorized use of the Platform under this Agreement)\nai_use:\n  stance: allowed\n  text: The Platform\
  \ enables the use of certain generative artificial intelligence (AI), large language models (LLMs),\n    and other machine learning (ML) functionality (“AI Features”)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any meta tags, \"hidden text\", robots, spiders, crawlers, or other tools, whether manual or automated,\n    to collect, scrape, index, mine, republish, redistribute, transmit, sell, license or download the Beautiful.ai\n    Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.beautiful.ai\n"
source_yaml_url: https://artifacts.apis.io/beautifulai/ai-preferences/beautifulai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from beautiful.ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Presentations
- Slides
- Design
- Productivity
- Collaboration
- Software-as-a-Service
---
