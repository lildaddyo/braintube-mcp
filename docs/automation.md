# BrainTube in n8n, Make and other automation tools

BrainTube reads YouTube videos, podcasts, articles and PDFs and answers with the exact passage and a link to that moment. Automation tools can use it three ways:

| Use | How | Best for |
| --- | --- | --- |
| AI agent tool | MCP server `https://mcp.brain-tube.com/mcp` (OAuth sign-in) | n8n AI Agent, Make AI agents, any MCP client |
| Read a YouTube link | `POST /api/watch` | "Video in, cited answer out" steps |
| Trigger on new saves | `GET /api/recent?since=` (polling) or `POST /api/webhooks` (instant) | "When I save a video, do X" |

## Sign in

- **MCP (agents):** add the server URL and choose OAuth. BrainTube opens its sign-in page; nothing to copy. n8n Cloud and Make callbacks are allowed.
- **REST (HTTP steps):** create an API key in the BrainTube app under Settings → AI Integrations and send it as `Authorization: Bearer bt_...`. In n8n that is a *Bearer Auth* credential; in Make, a header on the HTTP module. Creating webhooks needs a full-access key (read-only keys can only read).

Full API reference: <https://mcp.brain-tube.com/openapi.json>.

## REST endpoints used here

| Endpoint | What it returns |
| --- | --- |
| `POST /api/watch` `{url, question?, limit?}` | `200` the passages that answer, each with a moment link · `202` still transcribing, retry after `Retry-After` seconds · `400` not a YouTube link · `402` out of credits · `429` daily cap |
| `GET /api/items/{id}?cursor=` | The item's full text, paged (`metadata.next_cursor`) |
| `GET /api/recent?since=<ISO time>&limit=50` | Saves after `since`, oldest first, with `next_since` (pass it back next time) and `has_more` |
| `POST /api/webhooks` `{url}` | `201` with `secret` (shown once). BrainTube then POSTs new saves to `url` within about a minute |
| `GET /api/webhooks` · `DELETE /api/webhooks/{id}` · `POST /api/webhooks/{id}/test` | List, remove, send a signed `ping` |

### Webhook deliveries

```json
{ "event": "item.saved", "delivery_id": "…", "subscription_id": "…", "sent_at": "2026-12-22T20:42:58.000Z",
  "items": [ { "id": "…", "title": "…", "url": "…", "source_type": "youtube", "channel": "…", "summary": "…", "tags": [], "created_at": "…" } ],
  "has_more": false }
```

- Up to 50 items per POST; `has_more: true` means the next POST follows on the next minute.
- Headers: `X-BrainTube-Event`, `X-BrainTube-Delivery`, `X-BrainTube-Signature: t=<unix seconds>,v1=<hex>`.
- `v1` is HMAC-SHA256 of `<t>.<raw body>` with your `secret` as the key. Reject a request whose `v1` differs or whose `t` is more than 5 minutes old.
- Any non-2xx answer is retried after 1, 2, 4 … up to 60 minutes; after 20 failures in a row the webhook is switched off (`GET /api/webhooks` shows `last_error`).
- https on a public address only; at most 10 webhooks per account.

## n8n templates

Copy a block below, open a new n8n workflow and paste (Ctrl+V / Cmd+V). Then pick your credential on the BrainTube nodes. All three were run against the live API with n8n 2.50 on 2026-12-22.

### 1. Ask any YouTube video, get cited moments

Manual run → set the link and question → `POST /api/watch` → one item with `answer_markdown` (each passage with a "watch" link to the moment). Swap the first node for a Form, Telegram or Slack trigger to make it a bot. Credential: *Bearer Auth* with your `bt_` key.

The last node branches on the HTTP status: `ready`, `processing` (a new video is still being transcribed; run again after `retry_after_s`) or `refused` (with the reason, e.g. out of credits).

```json
{
  "name": "BrainTube: ask any YouTube video, get cited moments",
  "nodes": [
    {
      "id": "a1",
      "name": "Run it",
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [
        0,
        0
      ],
      "parameters": {}
    },
    {
      "id": "a2",
      "name": "Video and question",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        220,
        0
      ],
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "s1",
              "name": "url",
              "type": "string",
              "value": "https://www.youtube.com/watch?v=nepKKz-MzFM"
            },
            {
              "id": "s2",
              "name": "question",
              "type": "string",
              "value": "What makes FFmpeg so fast?"
            }
          ]
        },
        "options": {}
      }
    },
    {
      "id": "a3",
      "name": "BrainTube: read the video",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        440,
        0
      ],
      "parameters": {
        "method": "POST",
        "url": "https://mcp.brain-tube.com/api/watch",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={{ JSON.stringify({ url: $json.url, question: $json.question, limit: 3 }) }}",
        "options": {
          "response": {
            "response": {
              "neverError": true,
              "fullResponse": true
            }
          }
        }
      },
      "credentials": {
        "httpBearerAuth": {
          "id": "",
          "name": "BrainTube API key"
        }
      }
    },
    {
      "id": "a4",
      "name": "Cited answer",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        660,
        0
      ],
      "parameters": {
        "jsCode": "// 200 = ready, 202 = still transcribing (retry after Retry-After seconds), 4xx = refused (see watch.reason).\nconst r = $input.first().json;\nconst b = r.body ?? {};\nif (r.statusCode === 202) return [{ json: { status: 'processing', retry_after_s: Number(r.headers?.['retry-after'] ?? 30), item_id: b.watch?.item_id } }];\nif (r.statusCode !== 200) return [{ json: { status: 'refused', http: r.statusCode, reason: b.watch?.reason ?? b.error ?? b.message } }];\nconst row = (b.data ?? [])[0] ?? {};\nconst passages = (row.passages ?? []).map((p) => ({ text: p.text ?? p.content ?? '', moment: p.url ?? p.moment_url ?? null }));\nreturn [{ json: { status: 'ready', title: row.title, item_id: b.watch?.item_id ?? row.id, passages, answer_markdown: passages.map((p) => `- ${p.text.slice(0, 300)}${p.moment ? ` ([watch](${p.moment}))` : ''}`).join('\\n') } }];"
      }
    }
  ],
  "connections": {
    "Run it": {
      "main": [
        [
          {
            "node": "Video and question",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Video and question": {
      "main": [
        [
          {
            "node": "BrainTube: read the video",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BrainTube: read the video": {
      "main": [
        [
          {
            "node": "Cited answer",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

### 2. New saves, instantly (webhook, signature checked)

1. Paste the workflow and copy the **Production URL** of the *BrainTube webhook* node, then activate the workflow.
2. Register it once, with your full-access key:

   ```bash
   curl -X POST https://mcp.brain-tube.com/api/webhooks \
     -H "Authorization: Bearer bt_YOUR_KEY" -H "content-type: application/json" \
     -d '{"url":"https://YOUR-N8N/webhook/braintube-saves"}'
   ```

3. Copy `secret` from the answer into a new n8n **Crypto** credential (field *HMAC Secret*) and select it on *Expected signature*.
4. `POST /api/webhooks/{id}/test` sends a signed ping; then save a video in BrainTube and watch the execution.

Requests without a valid signature, or signed more than 5 minutes ago, leave through the false branch of *Signature OK and fresh?*. Tested with a real delivery (passed) and with a forged and an unsigned request (both rejected).

```json
{
  "name": "BrainTube: new saves instantly (webhook, signature checked)",
  "nodes": [
    {
      "id": "b1",
      "name": "BrainTube webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [
        0,
        0
      ],
      "webhookId": "5f0c7f0e-9a51-4c1e-8f3b-0b7a1e5a0001",
      "parameters": {
        "httpMethod": "POST",
        "path": "braintube-saves",
        "responseMode": "onReceived",
        "options": {}
      }
    },
    {
      "id": "b2",
      "name": "Expected signature",
      "type": "n8n-nodes-base.crypto",
      "typeVersion": 2,
      "position": [
        220,
        0
      ],
      "parameters": {
        "action": "hmac",
        "type": "SHA256",
        "encoding": "hex",
        "dataPropertyName": "expected",
        "value": "={{ ($json.headers['x-braintube-signature'] ?? '').split(',')[0].replace('t=', '') + '.' + JSON.stringify($json.body) }}"
      },
      "credentials": {
        "crypto": {
          "id": "",
          "name": "BrainTube webhook secret"
        }
      }
    },
    {
      "id": "b3",
      "name": "Signature OK and fresh?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.2,
      "position": [
        440,
        0
      ],
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "typeValidation": "loose",
            "version": 2
          },
          "combinator": "and",
          "conditions": [
            {
              "id": "i1",
              "operator": {
                "type": "string",
                "operation": "equals"
              },
              "leftValue": "={{ ($json.headers['x-braintube-signature'] ?? '').split('v1=')[1] }}",
              "rightValue": "={{ $json.expected }}"
            },
            {
              "id": "i2",
              "operator": {
                "type": "number",
                "operation": "lt"
              },
              "leftValue": "={{ Math.abs(Date.now() / 1000 - Number(($json.headers['x-braintube-signature'] ?? '').split(',')[0].replace('t=', ''))) }}",
              "rightValue": 300
            }
          ]
        },
        "options": {}
      }
    },
    {
      "id": "b4",
      "name": "Only new saves",
      "type": "n8n-nodes-base.filter",
      "typeVersion": 2.2,
      "position": [
        660,
        -80
      ],
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "typeValidation": "loose",
            "version": 2
          },
          "combinator": "and",
          "conditions": [
            {
              "id": "f1",
              "operator": {
                "type": "string",
                "operation": "equals"
              },
              "leftValue": "={{ $json.body.event }}",
              "rightValue": "item.saved"
            }
          ]
        },
        "options": {}
      }
    },
    {
      "id": "b5",
      "name": "One item per save",
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [
        880,
        -80
      ],
      "parameters": {
        "fieldToSplitOut": "body.items",
        "options": {}
      }
    }
  ],
  "connections": {
    "BrainTube webhook": {
      "main": [
        [
          {
            "node": "Expected signature",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Expected signature": {
      "main": [
        [
          {
            "node": "Signature OK and fresh?",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Signature OK and fresh?": {
      "main": [
        [
          {
            "node": "Only new saves",
            "type": "main",
            "index": 0
          }
        ],
        []
      ]
    },
    "Only new saves": {
      "main": [
        [
          {
            "node": "One item per save",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

### 3. New saves every 15 minutes (polling, no webhook to register)

Keeps its place with `next_since` in the workflow's static data, so each save comes through once. The first run looks back 24 hours. Use *Test now* to try it; activate the workflow for the schedule. Credential: *Bearer Auth* with your `bt_` key.

```json
{
  "name": "BrainTube: new saves every 15 minutes (polling)",
  "nodes": [
    {
      "id": "c1",
      "name": "Every 15 minutes",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [
        0,
        0
      ],
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "minutes",
              "minutesInterval": 15
            }
          ]
        }
      }
    },
    {
      "id": "c0",
      "name": "Test now",
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [
        0,
        200
      ],
      "parameters": {}
    },
    {
      "id": "c2",
      "name": "Cursor",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        220,
        0
      ],
      "parameters": {
        "jsCode": "// Keeps the last seen save time in the workflow's static data (kept between active runs).\nconst s = $getWorkflowStaticData('global');\nif (!s.since) s.since = new Date(Date.now() - 24 * 3600 * 1000).toISOString(); // first run: last 24 h\nreturn [{ json: { since: s.since } }];"
      }
    },
    {
      "id": "c3",
      "name": "BrainTube: saves since cursor",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        440,
        0
      ],
      "parameters": {
        "url": "https://mcp.brain-tube.com/api/recent",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [
            {
              "name": "since",
              "value": "={{ $json.since }}"
            },
            {
              "name": "limit",
              "value": "50"
            }
          ]
        },
        "options": {}
      },
      "credentials": {
        "httpBearerAuth": {
          "id": "",
          "name": "BrainTube API key"
        }
      }
    },
    {
      "id": "c4",
      "name": "One item per save",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        660,
        0
      ],
      "parameters": {
        "jsCode": "// Moves the cursor forward and emits one n8n item per new save (oldest first).\nconst r = $input.first().json;\nconst s = $getWorkflowStaticData('global');\nif (r.next_since) s.since = r.next_since;\nreturn (r.data ?? []).map((it) => ({ json: { id: it.id, title: it.title, url: it.url, source_type: it.source_type, channel: it.channel, summary: it.summary, tags: it.tags, saved_at: it.created_at } }));"
      }
    }
  ],
  "connections": {
    "Every 15 minutes": {
      "main": [
        [
          {
            "node": "Cursor",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Cursor": {
      "main": [
        [
          {
            "node": "BrainTube: saves since cursor",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "BrainTube: saves since cursor": {
      "main": [
        [
          {
            "node": "One item per save",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Test now": {
      "main": [
        [
          {
            "node": "Cursor",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

### BrainTube as an AI Agent tool

In an **AI Agent** node, add the tool **MCP Client Tool**:

| Field | Value |
| --- | --- |
| Endpoint | `https://mcp.brain-tube.com/mcp` |
| Server Transport | HTTP Streamable |
| Authentication | MCP OAuth2 (sign in to BrainTube when n8n asks) or Bearer Auth with a `bt_` key |
| Tools to include | All, or e.g. `watch_video`, `search_knowledge`, `fetch` |

The agent can then read any YouTube link it is given and search everything you saved, citing the moment it took each answer from.

## Make

Make has no BrainTube app yet; the built-in modules cover the same three uses.

### AI agents: MCP Client

Add BrainTube in Make's **MCP Client** with the URL `https://mcp.brain-tube.com/mcp` and OAuth. BrainTube allows Make's callback `https://www.make.com/oauth/cb/mcp`.

### Read a YouTube link: HTTP → Make a request

| Field | Value |
| --- | --- |
| URL | `https://mcp.brain-tube.com/api/watch` |
| Method | POST |
| Headers | `Authorization: Bearer bt_YOUR_KEY` |
| Body type / Content type | Raw / JSON |
| Request content | `{"url": "{{video link}}", "question": "{{question}}", "limit": 3}` |
| Parse response | Yes |

`data[1].passages[]` holds the answer; each passage has `text` and a `url` that opens the moment. Add a filter on the status code to handle `202` (still transcribing) and `402` (out of credits).

### New saves: Webhooks → Custom webhook (instant)

1. Add **Webhooks → Custom webhook**. Under advanced settings set **Get request headers: Yes** and **JSON pass-through: Yes**. Copy the address.
2. Register it once with `POST /api/webhooks` (an HTTP module run once, or the curl command above) and keep the `secret`.
3. Put a filter after the webhook. Condition:

   `sha256(replace(get(split(first(map(Headers[]; value; name; x-braintube-signature)); ","); 1); "t="; emptystring) + "." + value; hex; YOUR_SECRET; text)`

   Operator *Text: Equal to*, value:

   `replace(get(split(first(map(Headers[]; value; name; x-braintube-signature)); ","); 2); "v1="; emptystring)`

4. After the filter, **JSON → Parse JSON** with `value`, then iterate over `items`.

Make answers 200 before the filter runs, so a wrong secret drops deliveries silently: route failed checks to a log.

### New saves: polling instead

**HTTP → Make a request**, `GET https://mcp.brain-tube.com/api/recent?since={{last time}}&limit=50`, on a schedule. Store `next_since` in a Data store and pass it back on the next run.

*The Make steps follow Make's documented modules and functions; the n8n templates above are the ones run end to end.*
