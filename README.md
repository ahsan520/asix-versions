# ASIX releases

Downloads are on the **Releases** page of this repository (one release per version, tag `v<version>`):

- `asix-<version>-linux-<arch>.tar.gz`  the offline install bundle (if it comes in parts `.part-00`, `.part-01`, ..., join them first: `cat asix-<version>-linux-<arch>.tar.gz.part-* > asix-<version>-linux-<arch>.tar.gz`)
- `asix-nodes-<version>-linux-<arch>.tar.gz` (or `asix-broker-...` / `asix-indexer-...`)  only in releases that have it: the offline install bundle for the broker and Wazuh indexer VMs (`setup.sh` and `NODES.txt` inside)
- `SHA256SUMS` and `SHA256SUMS.sig`  the checksum list and its signature (copies are also in the folder `<version>/`)
- `release-public.pem`  the vendor's release public key (in the top folder of this repository and on every release)

Check a download before you install it:

```
openssl pkeyutl -verify -pubin -inkey release-public.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
sha256sum -c SHA256SUMS --ignore-missing
```
The first command must print `Signature Verified Successfully`, the second `OK`. If either fails, do not install. The install guide is `INSTALL.txt` inside the bundle.

## Upgrading to a newer version

1. Download the files of the newer release (the bundle you need, `SHA256SUMS`, `SHA256SUMS.sig`, `release-public.pem`) and check them (above).
2. Unpack the bundle in a **new** folder on the server and run `sudo ./install.sh` again. It upgrades in place on the running server.
3. Do **not** stop k3s or the pods first: the installer needs k3s running and replaces the ASIX pods itself. Expect a short interruption, so upgrade in a quiet period.
4. The database is backed up first (`/var/backups/asix/postgres`, last 10 kept). Your license, data and keys stay. Keep `/root/asix-backup-key.txt` copied off the server.
5. The installer upgrades ASIX and its images; it does not upgrade k3s itself when k3s is already installed.
6. Afterwards check: `sudo k3s kubectl get pods -A` (everything should show `Running`).

`releases.tsv` lists every release and `LATEST` holds the newest version. Created by scripts/release/publish-versions.sh. Do not edit by hand.
