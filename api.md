---
title: AresCentral API
description: 
layout: page
---

This is the spec for the public AresCentral API. To request access to the API, [contact Faraday](/feedback.html).

## Games Directory

Gives basic information about public/open AresMUSH games. Does not include games that have been down for an extended period, or games that have marked themselves as "In Development". However, it _does_ include games that are in Alpha/Beta.

### URL

`GET https://arescentral.aresmush.com/api/games`

### Authentication

You will need a client ID and API key from Faraday. Once you have those, use Bearer token auth with the form:

`Bearer YOUR_CLIENT_ID:YOUR_API_KEY`

### Response

Expect a JSON response of the available AresMUSH games with the following data:

| Field | Description |
| ---- |
| `name` | Game name |
| `description` | Game description (uses Markdown text). |
| `hostname` | Host name. |
| `port` | MUSH client port. |
| `genre` | Game category (Sci-Fi, Supernatural, Comic, etc.) |
| `website` | Web portal URL. |
| `last_ping` | When the game last checked in with AresCentral, in the form MM/DD/YYYY. |
| `status` | Gameplay status (Open, Alpha, Beta, etc.) |

### Polling

The games usually only update with the server once per day, so there is really no reason to poll more than once an hour.