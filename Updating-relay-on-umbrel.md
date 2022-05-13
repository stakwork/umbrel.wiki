### how to update

`docker pull sphinxlightning/sphinx-relay:v2.2.8`

That will print out:
`Digest: sha256:ff2fe17bb0a99f22627d590531fea6795810b1d4d739bd65048df2db04919aad`

That is the multi-arch hash

Update the `image` in `apps/sphinx-relay/docker-compose.yml`

Update the `version` in `apps/registry.json`. 

Make sure your auto-formatting didn't make a huge diff! Should just be the 2 lines.

Create a branch like `sphinx-relay-v2.2.8`

Open a PR to `getumbrel/umbrel` master branch with name like "Update sphinx relay to v2.2.8"