---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any means to scrape, index, data mine, or crawl any part of the Service including information from the Site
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
    llms_txt_url: https://grafana.com/llms.txt
    x-probed: https://grafana.com
  train_ai:
    stance: conditional
    text: use the Service to train, fine-tune, or distill competing products or services
  train_genai:
    stance: conditional
    text: use the Service to train, fine-tune, or distill competing products or services
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Grafana Loki
provenance_date: '2026-11-09'
provider_name: Grafana Loki
provider_slug: grafana-loki
slug: grafana-loki-ai-preferences
source_date: '2026-11-09'
source_filename: grafana-loki-ai-preferences.yml
source_heading: AI Preferences
source_page: https://grafana.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Grafana Loki\naid: grafana-loki\nurl: https://grafana.com/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Service to train, fine-tune, or distill competing products or services\ntrain_genai:\n  stance: conditional\n  text: use the Service to train, fine-tune, or distill competing products or services\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any means to scrape, index, data mine, or crawl any part of the Service including information from the\n    Site\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://grafana.com/llms.txt\n  x-probed: https://grafana.com\n"
source_yaml_url: https://artifacts.apis.io/grafana-loki/ai-preferences/grafana-loki-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Grafana Loki's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Logs
- Logging
- Log Aggregation
- Observability
- Monitoring
- Open Source
- LogQL
- OpenTelemetry
- Telemetry
- Kubernetes
- Cloud-Native
---
