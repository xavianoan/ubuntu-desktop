# FLOP Testnet miner pack (public path)

FLOP Testnet: test FLOP has no value, and nothing here promises gateway traffic or earnings.

This pack runs a miner on FLOP Testnet. The miner reaches the public RPC
(`wss://testnet.flop.network`), the public calibration mailbox
(`https://mailbox.testnet.flop.network`) and the public stake sponsor
(`https://faucet.flop.network`), and serves its own HTTPS session endpoint. `miner.env.example`
uses the `:stable` images; the pack was built only after each image `stable` pointed at met its
minimum version in `releases.json`, and `miner-worker` was 0.1.488 or later.
`./decode-policy.sh miner.env && $C pull && $C up -d` (step 3) updates to the current ones.

The pack is not signed. Its only integrity check is the SHA-256 published with the tarball:
compare it with `sha256sum flop-miner-pack-*.tar.gz` before you unpack anything.

Follow the [upgrade manual](https://docs.flop.network/docs/upgrade) for compatibility
and rollback. Retain resolved image digests; `:stable` is a moving tag.

The Testnet chain's block zero is
`0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`. `sponsor.sh` always signs
for it and `self-check.sh` compares it first.

## Host

- Ubuntu 22.04 or 24.04, Docker with Compose and the NVIDIA container toolkit
  (`docker info | grep -i nvidia` must print something), and `apt install jq curl openssl`.
- One NVIDIA GPU with at least 23,774 MiB as
  `nvidia-smi --query-gpu=memory.total --format=csv` reports it. The pack's model, Qwen3-8B, needs
  15.27 GiB of weights plus KV cache for its 40,960-token context, at `GPU_MEMORY_UTILIZATION` 0.9.
  A 16 GB or 20 GB card cannot load it. Check this before sponsorship: stake posted for a host
  that cannot load the model is wasted.
- A stable public DNS name for this machine (an A or AAAA record pointing at it) with inbound TCP
  80 and 443 open. Caddy (`docker-compose.tls.yml`) uses them to get a Let's Encrypt certificate
  and serve the session endpoint. If the host cannot take inbound traffic, run your own named
  tunnel from a fixed hostname to `http://127.0.0.1:8645` instead and leave
  `docker-compose.tls.yml` out below. Never use a quick tunnel whose hostname changes on restart.
- Open nothing else: the session port 8645 and the model backend stay on loopback.

Run everything as root from `/opt/flop-miner`:

```sh
mkdir -p /opt/flop-miner && tar xzf flop-miner-pack-*.tar.gz -C /opt/flop-miner --strip-components=1
cd /opt/flop-miner
CLI="$(sed -n 's/^FLOP_CLI=//p' miner.env.example)"
```

## 1. Create the miner account

Use a separate miner account and persistent state for each host. The pack's CLI image creates it
offline:

```sh
(umask 077; docker run --rm --network none "$CLI" --offline keys generate --type sr25519 --name flop-miner --show-secret --json > miner-key.json)
(umask 077; jq -r .mnemonic miner-key.json > signer)
read -rs FLOP_KEY_PASSWORD; export FLOP_KEY_PASSWORD; export MINER_SECRET="$(cat signer)"
docker run --rm --network none -e MINER_SECRET -e FLOP_KEY_PASSWORD -v /opt/flop-miner:/work "$CLI" --offline keys import --type sr25519 --secret-env MINER_SECRET --out /work/miner.json --password-env FLOP_KEY_PASSWORD
unset MINER_SECRET
echo "miner address: $(jq -r .address miner-key.json)"
```

Back up `miner-key.json` offline; never send it, the `signer` file or the phrase to anyone,
including FLOP.

### Approved operators: grant each miner yourself

If you run several miners, request approval of an operator key once with an
[access request](https://github.com/flop-labs/network/issues/new?template=access.yml), with how
many miners you plan. The operator key is a separate account, kept on a machine that is not a
miner host, with this pack and Docker. Create it there and send FLOP only its address:

```sh
CLI="$(sed -n 's/^FLOP_CLI=//p' miner.env.example)"
(umask 077; docker run --rm --network none "$CLI" --offline keys generate --type sr25519 --name flop-operator --show-secret --json > operator-key.json)
(umask 077; jq -r .mnemonic operator-key.json > operator-signer)
echo "operator address: $(jq -r .address operator-key.json)"
```

Once the approval is confirmed, grant each new miner from that machine, without asking again:

```sh
FLOP_NETWORK=testnet OPERATOR_SIGNER_FILE=operator-signer ./sponsor-grant.sh <miner address> > grant.json
```

`grant.json` is not secret: it names one miner account, which must still sign its own request.
Copy it to the miner host, for example to `/opt/flop-miner/grant.json`. A grant lasts 30 days
(`GRANT_DAYS=` up to 365). With `GENESIS=<chain genesis hash>` it signs without any network, so the
operator key can stay offline. Never copy the operator key to a miner host.

## 2. Sponsorship

```sh
./sponsor.sh                                   # automatic sponsorship, or an allowlisted address
GRANT_FILE=/opt/flop-miner/grant.json ./sponsor.sh   # a miner you granted
```

The Testnet sponsor approves a miner without a grant automatically while only a few automatically
sponsored miners are still calibrating (20 at once in its current policy), within rolling 24-hour
limits shared with granted miners. A grant or an allowlist entry passes the automatic cap. When
that cap is full, a request without a grant gets 429 until one of those miners calibrates.

It registers the miner and posts the locked test-FLOP stake its capacity needs, sized from live
chain state (about 35,000 FLOP for the 1M G_n/s cap ceiling at the current stake rate), and sends a
separate 250 FLOP spendable fee grant once. 200 or 201 is done, 503 means retry in a minute, 409
means already sponsored (or sponsored under another grant), 403 means the address is listed for the
other role or the grant is expired or not from an approved operator, and 429 means a daily limit or
your operator quota is used up, or too many automatically sponsored miners are still calibrating:
retry later. A later stake top-up, after calibration, uses the same command and needs an unexpired
grant; it is bounded by verified work, the live stake requirement and sponsor caps. Do not run
`miner register` yourself. Locked sponsored stake cannot pay transaction fees.

Sponsor only when the host can run step 3 right away. An automatically sponsored miner that has not
calibrated within the sponsor's grace (12 hours in its current policy) can have its stake unbonded,
and that account is then refused (`sponsorship_reclaimed`).

Before you run it, and before any retry, read `https://faucet.flop.network/limits`. It should show
`sponsor.miner.status` as `open`; `automatic_full` or `daily_limit_reached` means a request without a
grant gets 429 now. Never retry in a loop. A refusal prints its `reason`, `action` and wait: on
`retry_later` wait at least `retryAfterSeconds`, on `fix_request` change the request, and on
`report_to_operator` stop and report the `error` and `reason` lines.

## 3. Model, settings, start

Set `NAME` to the DNS name first, for example `NAME=flop-miner.example.com`.

```sh
./fetch-model.sh Qwen/Qwen3-8B b968826d9c46dd6066d109eabc6255188de91218 /opt/flop-miner/models/qwen3-8b
install -d -m 700 session-keys && (umask 077; set -C; openssl rand -hex 32 > session-keys/enclave.seed)
install -d -m 700 audit-keys && [ -e audit-keys/evidence.key ] || (umask 077; set -C; openssl rand -hex 32 > audit-keys/evidence.key)
cp miner.env.example miner.env && chmod 600 miner.env
sed -i -e "s/^SESSION_PUBLIC_HOST=.*/SESSION_PUBLIC_HOST=$NAME/" \
  -e "s/^INFERENCE_API_KEY=.*/INFERENCE_API_KEY=$(openssl rand -hex 32)/" \
  -e "s/^SESSION_AUTH_TOKEN=.*/SESSION_AUTH_TOKEN=$(openssl rand -hex 32)/" miner.env
C="docker compose --env-file miner.env -f docker-compose.miner.yml -f docker-compose.backend.yml -f docker-compose.tls.yml"
./decode-policy.sh miner.env && $C pull && $C up -d
curl -s -o /dev/null -w '%{http_code}\n' "https://$NAME/session/info"
```

`decode-policy.sh` fills `DECODE_POLICY` and `DECODE_POLICY_HASH`, which the pack leaves empty.
The Qwen3-8B policy binds a serving profile, so it also writes the `MAX_MODEL_LEN` and
`MAX_NEW_TOKENS` (40,960) the profile fixes; do not edit them.
It takes the policy that <https://flop.network/releases.json> publishes for `MODEL_HASH` under
`models`, hashes it the way the chain does, and writes it only if the finalized chain allowlists
that hash for the model. Otherwise it exits non-zero, changes nothing, and the `&&` keeps Compose
from starting. Run the same line again for later restarts, so a policy the chain has since dropped
is refused. The hash binds the JSON, so the manifest host needs no trust.

The last command must print 401; the first certificate can take a minute. With your own tunnel,
leave `-f docker-compose.tls.yml` out of `C`. Never overwrite `session-keys/enclave.seed` later.

`audit-keys/evidence.key` (`SESSION_AUDIT_EVIDENCE_KEY_FILE` in `miner.env`) encrypts the worker's
audit evidence store, which readiness needs: without it `/session/info` stays `is_ready: false`.
The store keeps encrypted session turns, retirement bundles and repair records in the
`worker-data` volume until you delete them, and enables audit handoff. Create the key once, back it
up with the session seed and never replace it.

The worker declares the GPU, publishes its calibration key and its endpoint to the public mailbox,
and answers calibration jobs by itself. The Testnet calibration oracle sends 64 jobs, and the
worker accepts the result after at least 600 blocks. Watch it at <https://testnet.flopscan.io/>
and keep the miner running: calibration jobs left unanswered are penalized.

The GPU declaration is what gives the miner a calibration target for its hardware class; without
one it calibrates to the ordinary pack's cap. Check that the worker log has a `[gpu] declared` line
(`$C logs worker | grep '\[gpu\]'`). Only if it is missing or names the wrong GPUs, declare them by
hand:

```sh
nvidia-smi --query-gpu=name,memory.total --format=csv,noheader,nounits > gpus.csv
docker run --rm -e FLOP_KEY_PASSWORD -v /opt/flop-miner:/work "$CLI" --network testnet --keystore /work/miner.json --password-env FLOP_KEY_PASSWORD miner declare-gpu --nvidia-smi /work/gpus.csv
```

Gateway admission is automatic once the miner is registered, bonded, calibrated and ready and its
public endpoint answers the signed info proof. `MINER_MAX_CONCURRENT_SESSIONS` (default 4) divides
the calibrated cap into the per-channel rate: fewer sessions give each channel more capacity.

## Check a running miner

`sudo ./self-check.sh` (add `--json` for an agent, and `--no-tls` if you run your own tunnel
instead of `docker-compose.tls.yml`) checks the miner from this directory. It is read-only: it
never restarts, signs or rotates anything and prints no credential. It first checks that
`FLOP_RPC` serves the Testnet genesis, then follows the gateway admission writer's order: Compose
services, authenticated loopback readiness, finalized registration and accepted calibration (read
through `FLOP_CLI`), DNS, the anonymous 401, one fresh `/session/info-proof` challenge, and the
worker's last endpoint-ad line. It exits non-zero on any FAIL. Fix the first one; the worker
republishes its ad every 5 minutes. It does not verify the proof signature or capacity bond and
cannot see the gateway listing, and probing your own name from the host can differ from an outside
probe (hairpin NAT). Passing does not establish gateway listing or paid work.

## Serve a model across GPUs

The backend and inventory services expose all host GPUs (`count: all`), while
`TENSOR_PARALLEL_SIZE` selects serving ranks and defaults to `1`. Exposing more GPUs
does not make the model use them. Qwen3-8B serves on one GPU; leave `TENSOR_PARALLEL_SIZE` unset.
Another model needs the model/GPU topology supported by the network release and its own capture,
calibration and admission checks. See the
[miner manual](https://docs.flop.network/docs/run-miner) for host selection and fee funding.

## Network and TLS

For a custom tunnel, follow “Public endpoint requirements” in the
[miner manual](https://docs.flop.network/docs/run-miner).

- **Who connects to the session endpoint.** Any agent that has your endpoint may open a session
  with you directly, from any address, for example `flop session run --via force` pointed at you.
  There is no public miner directory yet, so today most sessions come through the Testnet gateway
  (`https://gateway.testnet.flop.network`). The gateway is one client, with its renewer (endpoint
  probes) and admission writer (the signed info proof checked before a miner is listed). FLOP does
  not publish its addresses for allowlisting: keep the session port open to any client. Sessions
  are bound to a funded channel, and the worker limits each client's request rate. Calibration, the
  mailbox and the RPC are all outbound from the miner, and session evidence goes to the data
  availability providers the chain assigns (the pack sets no `DA_URL`).
- **Another port.** Set `SESSION_PUBLIC_HOST=<name>:<port>` for any port but 443, which is written
  without a port. The worker signs that URL into its endpoint ad, and the gateway dials it.
- **Your own TLS.** Any publicly trusted certificate that covers the name works, wildcards
  included. Leave `docker-compose.tls.yml` out and proxy to `http://127.0.0.1:8645` from loopback
  or a private address, setting or appending `X-Forwarded-For`. The worker takes the client from
  the last entry, and only from such a proxy, for its per-client limits. Port 80 is needed only by
  the Caddy sidecar, to obtain its certificate.

## Rules

- Never share the secret phrase, `signer`, keystore password, `SESSION_AUTH_TOKEN` or
  `INFERENCE_API_KEY`.
- Expose only the session endpoint's port (80 and 443 with the Caddy sidecar), or your tunnel.
- A rented VM bills until it is deleted. When you stop mining, stop the worker, run
  `sudo ./retire.sh` to deregister the miner on chain (sponsored stake unbonds and goes back to its
  sponsor; an open session or dispute refuses it until it settles), then delete the VM.
- A retired miner still counts toward an operator's quota.
