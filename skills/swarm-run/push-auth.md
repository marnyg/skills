# Pushing when no credential helper has a token

Read this only when the push in `/skill:swarm-run` §6 fails on authentication. Recipes are per
provider. A recipe that belongs to a single repo is better kept in that repo's `AGENTS.md`.

## Azure DevOps with only `az login`

The GUID is the Azure DevOps resource ID, the same for every organisation.

```bash
TOKEN=$(az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv)
git -c http.extraHeader="Authorization: Bearer $TOKEN" push
GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=http.extraHeader GIT_CONFIG_VALUE_0="Authorization: Bearer $TOKEN" bd dolt push
```
