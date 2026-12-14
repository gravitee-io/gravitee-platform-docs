---
description: >-
  Set up AI Gateway without the console. A script or a coding agent goes from
  nothing to a first model call through the management API, one command per step.
noIndex: true
---

# Set up with a script or a coding agent

From an installation with no hub to a model answering through the gateway: one person with one key, allowed one model of one provider. Twelve steps after the opening block, each a command to run as written, in order, in bash or zsh. Every call to this API below is played against the code on every build (`FirstSetupGuideTest`); the two that are not this API's (step 3, the platform's, and step 11, the gateway's) are marked. The values a later step needs are `hubId`, `credentialId`, `model`, `groupId`, `principalId`, `gatewayUrl`, `llmPath` and the key's secret, `apiKey`.

## If you are a coding agent

- This page is complete: follow it step by step, and do not look for another way.
- Before step 3, read `GET /hubs/{hubId}` with the id step 1 gave: on a hub that already has connections, groups or keys, see "Running it again" and tell the user what is there.
- Ask, do not guess: the installation's management and gateway addresses, its organization and environment, which provider and which model. The defaults of the guide's opening block are a local installation's; under it is how to find them on Gravitee Cloud from the console's address alone.
- Two things only a person can give you: a personal access token of their Gravitee user, and the provider's key. Ask for each in a file only they read, or for the key in the environment variable `PROVIDER_API_KEY` when your shell inherits their environment. Load them in the command that needs them (`GRAVITEE_TOKEN=$(cat /path/to/token)`, `PROVIDER_API_KEY=$(cat /path/to/key)`). Never ask for either in the conversation.
- Never print, echo or log the token, the provider's key or the hub key of step 8, and never write one into a command as a literal. The guide's commands keep them in variables: keep them that way.
- Run the commands as written. Each prints one line to check before going on. Shell variables do not outlive a command in most agent shells: after each step append the values it kept to a file as `name='value'` lines, in single quotes, and source that file before the next (`hubId`, `credentialId`, `model`, `groupId`, `principalId`, `keyId`, `gatewayUrl`, `llmPath`, and the opening block's `management`, `gateway`, `organization`, `environment`, `GRAVITEE_API`, `provider`, `upstreamId`). Keep the key's secret, `apiKey`, apart, in the file the user named, readable by them only (step 8 shows the line), and read it back for step 11.
- Stop at the first call that is refused, read its `message`, and look it up under "When a call is refused". Do not retry a refused call unchanged.
- Run step 11's command once: it spends the user's provider quota. Its own retries happen only on the gateway's 404, before any call reaches the provider.
- Take operations, fields and paths from the [OpenAPI description](https://openapi.gitbook.com/o/8qli0UVuPJ39JJdq9ebZ/spec/ai-gateway-management-api.json), never from memory: an operation it does not list does not exist.
- When done, tell the user: the provider and model connected, the group, the person and the key's hint (never its secret), where you stored the secret, the address to call, and the model's answer.

## The commands

The commands need `curl` and `jq`. They keep each value a later step needs in a shell variable, so run them in one shell, or write the values to a file between two. A call the API refuses answers a 4xx status and a JSON `message`, which `curl -s` does not show: when a kept value comes out `null` or empty, run the call again with `-w '%{http_code}'` and read the answer, except step 8, whose answer holds the key's secret and which creates a key each time.

```bash
# The installation: where its management API and its gateway listen, its organization and its environment.
management="http://localhost:8083"
gateway="http://localhost:8082"
organization="DEFAULT"
environment="DEFAULT"
export GRAVITEE_API="$management/gamma/organizations/$organization/environments/$environment/modules/aihub"
read -rs GRAVITEE_TOKEN   # paste a personal access token: it is not shown, and stays out of the shell's history
# In a script or an agent's shell, read it from a file only its user reads: GRAVITEE_TOKEN=$(cat /path/to/token)
provider="..."
upstreamId="..."
```

- `provider`: The id of the provider to connect, as step 2 lists them (`openai`, `anthropic`, `google`, ...). Not sure which id: run steps 1 and 2 first, then set it.
- `upstreamId`: The id of the model to offer, as that provider knows it and as step 2 lists it.

`management`, `gateway`, `organization` and `environment` above are a local installation's. Every other installation has its own, and on Gravitee Cloud every account does. There, ask the user for the address their console is open at, and take from it:

- `environment`: the word after `/environments/` in that address.
- `management`: that address up to its first `/`, with `gamma-console` in the host name replaced by `gamma-api`.
- `organization`: the `organizationId` that `curl -s "$management/gamma/ui/bootstrap"` answers, which needs no token.
- `gateway`: leave it empty. Step 9 reads the address from the hub.
- The token: the user makes it in the console, under the account menu, My Account, Personal access tokens.

Check them with step 1 before anything else: when it answers no hub id, the values are wrong. Stop and ask the user, do not try others.

## 1. Open the hub

Creates the hub of the environment the first time, and answers the one already there afterwards, with its id and slug only. Keep the id: every other call is made under it. A hub just opened already has one access group, "All models" (`allModels`: every model the hub offers, whatever its `models` lists), and its opener as a principal.

`POST /hubs` (`open`)

```bash
answer=$(curl -s -X POST "$GRAVITEE_API/hubs" \
  -H "Authorization: Bearer $GRAVITEE_TOKEN"
)
printf '%s' "$answer" | jq -r '"hub: \(.id) (\(.slug))"'
hubId=$(printf '%s' "$answer" | jq -r '.id')
```

## 2. See which providers and models exist

The catalog of providers the hub can connect to, each with how it takes its key and its models. Set `provider` and `upstreamId` to the ids chosen here.

`GET /hubs/{hubId}/llm-providers` (`llmProvidersList`)

```bash
answer=$(curl -s "$GRAVITEE_API/hubs/$hubId/llm-providers" \
  -H "Authorization: Bearer $GRAVITEE_TOKEN"
)
printf '%s' "$answer" | jq -r '.[] | "\(.id) (\(.authType)): \([.models[].id] | join(", "))"'
```

## 3. Store the provider's key as a platform credential

The hub stores no provider key: a connection names a platform credential by id. This call is the platform's credentials API, not this module's. It takes the key from the environment variable `PROVIDER_API_KEY` when it is set, and asks for it otherwise, unseen and out of the shell's history: the key is never written in a command, and the answer does not carry it back. The catalog says how the provider takes its key (`authType`): as a Bearer token, or as an API key in the header it names. A credential of the other kind is refused at step 4. With a credential that already exists (console, Credentials), skip this step and set `credentialId` to its id.

```bash
# Paste the provider's key when it is not in PROVIDER_API_KEY already: it is not shown.
if [ -z "$PROVIDER_API_KEY" ]; then read -rs PROVIDER_API_KEY; fi
how=$(curl -s "$GRAVITEE_API/hubs/$hubId/llm-providers" -H "Authorization: Bearer $GRAVITEE_TOKEN" \
  | jq -c --arg id "$provider" '.[] | select(.id == $id) | {authType, headerName}')
case "$(printf '%s' "$how" | jq -r '.authType')" in
  bearer) credential=$(PROVIDER_API_KEY="$PROVIDER_API_KEY" jq -n --arg name "$provider key" \
    '{name: $name, strategy: "BEARER", values: {token: env.PROVIDER_API_KEY}}') ;;
  api-key) credential=$(printf '%s' "$how" | PROVIDER_API_KEY="$PROVIDER_API_KEY" jq --arg name "$provider key" \
    '{name: $name, strategy: "API_KEY", configuration: {headerName}, values: {value: env.PROVIDER_API_KEY}}') ;;
  *) credential="" ;;
esac
if [ -z "$PROVIDER_API_KEY" ] || [ -z "$credential" ]; then
  echo "nothing stored: PROVIDER_API_KEY is empty, or the catalog has no provider '$provider' (step 2)"
else
  answer=$(printf '%s' "$credential" | curl -s -X POST \
    "$management/gamma/organizations/$organization/environments/$environment/credentials" \
    -H "Authorization: Bearer $GRAVITEE_TOKEN" -H "Content-Type: application/json" -d @-)
  credentialId=$(printf '%s' "$answer" | jq -r '.id')
  echo "credentialId: $credentialId"
fi
unset credential
```

## 4. Connect a provider and pick its models

`models` lists what the connection offers, each by the id the provider knows it by. The answer is the whole hub: the models it now offers are in the `models` of its LLM API (the one of `apis` whose `kind` is `LLM`). The hub creates its LLM API with the connection and keeps it stopped (`started` false, `pendingDeploy` true) while the hub has no access key: the first key, at step 8, starts it, with nothing more to call.

`POST /hubs/{hubId}/llm/connections` (`addConnection`)

```bash
answer=$(curl -s -X POST "$GRAVITEE_API/hubs/$hubId/llm/connections" \
  -H "Authorization: Bearer $GRAVITEE_TOKEN" -H "Content-Type: application/json" -d @- <<EOF
{
  "provider": "$provider",
  "name": "Main provider",
  "credentialId": "$credentialId",
  "models": [{
    "upstreamId": "$upstreamId"
  }]
}
EOF
)
printf '%s' "$answer" | jq -r '"models offered: \(.apis[] | select(.kind == "LLM") | .models | join(", "))"'
model=$(printf '%s' "$answer" | jq -r '.apis[] | select(.kind == "LLM") | .models[0]')
```

## 5. Say who may use which models

An access group names the models its members may call. The answer is the whole hub: the group is found by its name, as the hub has others.

`POST /hubs/{hubId}/access-groups` (`createAccessGroup`)

```bash
answer=$(curl -s -X POST "$GRAVITEE_API/hubs/$hubId/access-groups" \
  -H "Authorization: Bearer $GRAVITEE_TOKEN" -H "Content-Type: application/json" -d @- <<EOF
{
  "name": "Developers",
  "models": ["$model"]
}
EOF
)
printf '%s' "$answer" | jq -r '"access groups: \([.accessGroups[].name] | join(", "))"'
groupId=$(printf '%s' "$answer" | jq -r '.accessGroups[] | select(.name == "Developers") | .id')
```

## 6. Add the person or agent

`kind` is `PERSON` or `AGENT`. The answer is the whole hub, which counts principals but does not list them: the count goes up by one.

`POST /hubs/{hubId}/principals` (`createPrincipal`)

```bash
answer=$(curl -s -X POST "$GRAVITEE_API/hubs/$hubId/principals" \
  -H "Authorization: Bearer $GRAVITEE_TOKEN" -H "Content-Type: application/json" -d @- <<EOF
{
  "name": "Ada Lovelace",
  "kind": "PERSON",
  "email": "ada@example.com",
  "accessGroupIds": ["$groupId"]
}
EOF
)
printf '%s' "$answer" | jq -r '"principals: \(.counts.principals)"'
```

## 7. Find the id they were given

Principals are listed apart from the hub, paged and searched.

`GET /hubs/{hubId}/principals` (`principals`)

```bash
answer=$(curl -s -G "$GRAVITEE_API/hubs/$hubId/principals" \
  -H "Authorization: Bearer $GRAVITEE_TOKEN" --data-urlencode "q=ada@example.com"
)
printf '%s' "$answer" | jq -r '"found: \(.data | length) (\(.data[0].name))"'
principalId=$(printf '%s' "$answer" | jq -r '.data[0].id')
```

## 8. Give them a key

The answer carries the key's secret in `secret`, this once: store it, it cannot be read again. The last line of the command, to complete with a path, does it. `key.id` is the key's id, which revoking it or replacing its secret asks. The key calls with its principal's access groups. The hub's first key starts its LLM API: its `started` is true in this answer.

`POST /hubs/{hubId}/access-keys` (`createAccessKey`)

```bash
answer=$(curl -s -X POST "$GRAVITEE_API/hubs/$hubId/access-keys" \
  -H "Authorization: Bearer $GRAVITEE_TOKEN" -H "Content-Type: application/json" -d @- <<EOF
{
  "name": "Ada's laptop",
  "principalId": "$principalId"
}
EOF
)
printf '%s' "$answer" | jq -r '"key: \(.key.hint), LLM API started: \(.hub.apis[] | select(.kind == "LLM") | .started)"'
apiKey=$(printf '%s' "$answer" | jq -r '.secret')
keyId=$(printf '%s' "$answer" | jq -r '.key.id')
# Store the secret where its owner reads it and nobody else does, for example:
# ( umask 077; printf '%s' "$apiKey" > /path/to/key )
```

## 9. Find the address to call

Model calls do not go through this API but through the gateway: at `gatewayUrl`, under the `path` of the hub's LLM API. On an installation that has not set its gateway address, `gatewayUrl` is null or the platform's placeholder, `https://api.company.com`: never send a key there. The lines after the call take the gateway's own address, `gateway` of the opening block, in its place.

`GET /hubs/{hubId}/settings` (`settingsGet`)

```bash
answer=$(curl -s "$GRAVITEE_API/hubs/$hubId/settings" \
  -H "Authorization: Bearer $GRAVITEE_TOKEN"
)
gatewayUrl=$(printf '%s' "$answer" | jq -r '.gatewayUrl')
case "$gatewayUrl" in null|""|https://api.company.com) gatewayUrl="$gateway" ;; esac
echo "gateway: $gatewayUrl"
```

## 10. Find the path of the hub's LLM API

`GET /hubs/{hubId}` (`hubGet`)

```bash
answer=$(curl -s "$GRAVITEE_API/hubs/$hubId" \
  -H "Authorization: Bearer $GRAVITEE_TOKEN"
)
llmPath=$(printf '%s' "$answer" | jq -r '.apis[] | select(.kind == "LLM") | .path')
echo "path: $llmPath"
```

## 11. Call a model

With the key, through the gateway, in the OpenAI format. This call is the gateway's, not this API's. A gateway loads an API a few seconds after it is started and answers 404 until then, so the command asks again meanwhile, for a minute at most. It prints the status, then the model's answer on a 200, or what the gateway or the provider refused the call with.

```bash
for try in $(seq 1 30); do
  answer=$(curl -s -w '\n%{http_code}' "$gatewayUrl$llmPath/chat/completions" \
    -H "Authorization: Bearer $apiKey" -H "Content-Type: application/json" -d @- <<EOF
{ "model": "$model", "messages": [{ "role": "user", "content": "Hello" }] }
EOF
  )
  code=$(printf '%s' "$answer" | tail -n 1)
  if [ "$code" != "404" ]; then break; fi
  sleep 2
done
echo "status: $code"
printf '%s' "$answer" | sed '$d' | jq -r '.choices[0].message.content // .' 2>/dev/null \
  || printf '%s\n' "$answer" | sed '$d'
```

## 12. Check what was spent

What the hub's calls cost so far. The figures come from the gateway's analytics: a call shows a little after it is made, so zeros right after the first call do not mean it was lost.

`GET /hubs/{hubId}/usage` (`usage`)

```bash
answer=$(curl -s "$GRAVITEE_API/hubs/$hubId/usage" \
  -H "Authorization: Bearer $GRAVITEE_TOKEN"
)
printf '%s' "$answer" | jq -r '"requests: \(.hub.requests), tokens: \(.hub.tokens), cost: \(.hub.cost)"'
```

## Done when

Step 11 prints `status: 200` and a sentence from the model. The hub then has one connection ("Main provider") offering one model, one access group ("Developers") allowing it, one principal in that group, and one key of that principal, whose secret is in `apiKey` and nowhere else: store it where the person can get it (a file only they read, a secret manager), never in a message or a log. Anything OpenAI-compatible calls the hub with `$gatewayUrl$llmPath` as its base URL and that key.

## When a call is refused

A refusal is a status and a JSON `message` saying why. Read the message before trying anything else, and do not send the same call again unchanged.

| Where | Status | What it means | What to do |
| --- | --- | --- | --- |
| Any step | 401 | The token is missing, mistyped or revoked. | Set `GRAVITEE_TOKEN` again. |
| Any step | 403 | The user lacks the permission the operation's description names. | Ask an administrator of the hub for the role. |
| Any step | 400 `Invalid organization or environment` | `organization` or `environment` of the opening block is wrong. | Correct it and start again at step 1. |
| Any step under `/hubs/{hubId}` | 404 `Hub [...] not found` | `hubId` is empty or is another environment's. | Run step 1 again. |
| Step 3 | `credentialId: null` | The platform refused the credential. | `printf '%s' "$answer" \| jq -r '.message'` says why. |
| Step 4 | 400 `the credential ... is an API key credential, but ... takes a Bearer one` (or the reverse) | The credential is not of the kind the provider takes. | Run step 3 again: it reads the kind from the catalog. |
| Step 4 | 409 `a connection named ... already exists` | The step was done before, and kept no `model` this time. | Set `model` from `GET /hubs/{hubId}` (the first of the LLM API's `models`), then go on to step 5. |
| Step 4 | 409 `already offered by another connection` | Another connection of the hub offers that model. | Use that one: set `model` to the model's name and go on to step 5. |
| Step 6 | 409 `... already has the email ...` | The step was done before. | Go on to step 7, which finds the principal. |
| Step 11 | 000 | Nothing listens at `gatewayUrl`. | Check `gatewayUrl` (step 9) and `gateway` of the opening block. |
| Step 11 | 404 for more than a minute | No gateway serves the hub's LLM API at that address. | Check `gatewayUrl` (step 9) and that step 8 answered `LLM API started: true`. |
| Step 11 | 401 | The gateway does not know the key. | Check `apiKey` is the `secret` of step 8, whole. |
| Step 11 | 403 `Your access groups do not include this model` | The key's principal may not call `model`. | Check steps 5 and 6: the group allows the model, the principal is in the group. |
| Step 11 | Another status, with the provider's own message | The provider refused the call: a wrong key, no quota, a model it does not serve. | Correct it at the provider, or store the right key (step 3) and connect again. |

## Running it again

Step 1 answers the hub already there and changes nothing, and prints the same line either way. What a hub already has is in `GET /hubs/{hubId}`: `counts`, the names in `accessGroups`, the connections in `apis[0].connections` (no `apis` at all on a hub with no connection). Steps 2, 7, 9, 10 and 12 only read. The others add something each time, so skip those already done:

- Step 3 stores another credential of the same name.
- Step 4 is refused (409) while a connection of that name exists, and then keeps no `model`: see the table above.
- Step 5 creates a second access group named "Developers": step 5's `groupId` then holds two ids and step 6 is refused. Skip step 5 once the group exists.
- Step 6 is refused (409) while a principal has that email.
- Step 8 creates one more key each time, each with its own secret.
- Step 11 calls the model, and spends the provider's quota, each time.

## Undoing it

In this order, each a `DELETE` under `$GRAVITEE_API/hubs/$hubId`: the principal (`/principals/$principalId`, which revokes its keys), the access group (`/access-groups/$groupId`, refused while a principal is in it), the connection (`/llm/connections/main-provider`; the hub's LLM API goes with its last connection). Then the credential, on the platform: `DELETE $management/gamma/organizations/$organization/environments/$environment/credentials/$credentialId`. The hub itself stays, empty.
