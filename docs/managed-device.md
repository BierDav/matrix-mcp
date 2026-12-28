# Managed device (BierDav fork)

This fork adds one feature to matrix-mcp: it can drive one account with a
Matrix device the deployment owns, so its crypto store is disposable and the
server can move between nodes with an empty volume.

Upstream, the device belongs to the MCP client's login (the bearer's device).
Lose the store and the device is stranded: the client has to log in again with
a new device and somebody has to paste the recovery key into `/setup`. That
makes the store volume precious and pins the pod to one node.

## Configuration

| Variable | |
|---|---|
| `MATRIX_MCP_MANAGED_SESSION_FILE` | JSON file `{"user_id", "device_id", "access_token"}`: a session with a device of its own for the managed account. Extra fields are ignored. |
| `MATRIX_MCP_RECOVERY_KEY_FILE` | Optional. The managed account's Secret Storage recovery key (or passphrase). Needs the session file. |

A configured file that cannot be read or parsed stops the server at start; it
never falls back to the bearer.

## Behaviour

- Requests for the managed account are still authenticated by introspecting
  their bearer at MAS, as before. The Matrix client, though, is built with the
  managed session's token and device, never with the bearer.
- At start the server builds that client, waits up to ten minutes until the
  homeserver's `/keys/query` lists the device, then, if a recovery key is
  configured and the device lacks the cross-signing or key backup keys, runs
  `recovery().recover(key)`: the same import `/setup` does. The device is then
  cross-signed and holds the key backup key, so history decrypts from key
  backup. The log says `recovered the managed device` when it worked.
  `recover()` signs the device before it imports the key backup key, so a
  homeserver too slow for that one upload leaves a device that looks
  cross-signed but decrypts no history. A failed recovery is therefore tried
  again with a growing pause (20 tries, about two and a half hours), and a
  device without the key backup key counts as not recovered at the next start.
- While that runs, the split-brain self-heal does not judge the device (its
  keys are still on their way up), so it cannot wipe the store it waits on.
- `read_recent_messages` and `read_thread` wait for the key backup pull they
  start on undecryptable events, then read once more. Upstream pulls in the
  background and only a later read decrypts; with a new, empty store per pod
  that would make the first read of every encrypted room come back opaque.
  This applies to every account.
- Other accounts otherwise behave exactly as upstream.

## Who writes the session file

Something with MAS admin rights, before the server starts. In the reference
deployment an init container
([selfhosted-platform `manifests/matrix-mcp/device-session.py`](https://gitea.quickme.at/example-cluster/selfhosted-platform))
creates a MAS personal session with scope
`urn:matrix:client:api:* urn:matrix:client:device:<new id>` for a new, empty
volume, and revokes the sessions of earlier pods. Revoking ends their tokens at
once and removes their devices, which also fences an old pod that is still
running on a node cut off from the cluster.
