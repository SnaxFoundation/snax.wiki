[Basic config.ini is required](https://raw.githubusercontent.com/SnaxFoundation/snax/master/Docker/config.ini)

### Required parameters for mainnet:
* `chain-state-db-size-mb = 60000`
* `reversible-blocks-db-size-mb = 3400`
* `max-transaction-time = 30000`
* `p2p-server-address = you.public.ip:9876`
* `agent-name = "you_producer_name"`
* `network-version-match = 1`

### Required parameters for testnet:
* `chain-state-db-size-mb = 30000`
* `reversible-blocks-db-size-mb = 3400`
* `max-transaction-time = 30000`
* `p2p-server-address = you.public.ip:9876`
* `agent-name = "you_producer_name"`
* `network-version-match = 1`