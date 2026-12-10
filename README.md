# SRVCHECK

![CI Status](https://github.com/openbitlab/srvcheck/actions/workflows/ci.yaml/badge.svg)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Srvcheck helps you monitor blockchain nodes and be promptly informed about unexpected scenarios.

It supports these ecosystems:
- **Substrate**
- **Tendermint**
- **Tezos**
- **Solana**
- **Aptos**
- **Near**
- **Monad**
- **Octra**

It also supports all types of Celestia nodes:
- **Light node**
- **Full node**
- **Bridge node**
- **Validator node**

It supports these notification outputs:
- **stdout**
- **telegram chats**

And it offers many features thanks to the following tasks:
- **TaskAutoUpdater**: automatic updates for srvcheck when a new release is found
- **TaskChainStuck**: check if the chain is stuck
- **TaskChainLowPeer**: check if the number of connected peers is low
- **TaskChainSynching**: check if the node is synching new data availability samples (available for Light and Full nodes), or is synching blocks (valid for Bridge and Validator nodes)
- **TaskChainUnreachable**: check if the node is unreachable, and consequently down
- **TaskSystemCpuAlert**: check if the cpu usage is too high
- **TaskSystemUsage**: send daily stats about disk usage, uptime, memory usage and other metrics
- **TaskNewRelease**: check if there is a new release of the installed node
- **TaskSystemDiskAlert**: check if the disk usage is too high
- **TaskSystemRamAlert**: check if the ram usage is too high


**Solana** specific tasks:
- **TaskSolanaHealthError**
- **TaskSolanaDelinquentCheck**
- **TaskSolanaBalanceCheck**
- **TaskSolanaLastVoteCheck**
- **TaskSolanaEpochActiveStake**
- **TaskSolanaLeaderSchedule**
- **TaskSolanaSkippedSlots**

**Aptos** specific tasks:
- **TaskAptosHealthError**
- **TaskAptosValidatorProposalCheck**
- **TaskAptosCurrentConsensusStuck**

**Tendermint** specific tasks
- **TaskTendermintBlockMissed**
- **TaskTendermintNewProposal**
- **TaskTendermintPositionChanged**
- **TaskTendermintHealthError**

**Substrate** specific tasks:
- **TaskSubstratePayouts**
- **TaskSubstrateTurboflakesGrade**
- **TaskSubstrateNewReferenda**
- **TaskBlockProductionCheck**
- **TaskSubstrateBlockProductionReport**
- **TaskSubstrateBlockProductionReportCharts**

**Near** specific tasks:
- **TaskNearBlockMissed**
- **TaskNearChunksMissed**
- **TaskNearCheckProposal**
- **TaskNearCheckKicked**

**Monad** specific tasks:
- **TaskMonadTimeoutDetection**: detect skipped rounds for the validator with per-timeout alerts and recovery notifications when a finalized block is observed
- **TaskMonadBlockProductionReport**: report block production stats at the end of each epoch, including the number of blocks proposed by the validator and the overall percentage
- **TaskMonadFinalizationLag**: check if the time between block creation and finalization exceeds a configurable threshold (default 5000ms), and notify when lag recovers

**Octra** specific tasks:
- **TaskOctraVotingStatus**: check if the validator stopped voting (`voting = disabled`), alerting after a configurable number of consecutive checks and notifying on recovery
- **TaskOctraValidatorActive**: check if the validator is in the active validator set (or scheduled for activation)
- **TaskOctraConsensusPeers**: check if the number of consensus peers is too low
- **TaskOctraNewRelease**: check if the running `source_commit` differs from the upstream `SOURCE_COMMIT` of the lite_node repository
- **TaskOctraBalanceReport**: daily report of the validator account balance (where rewards accrue), its delta, and the consensus weight

**Celestia** Light and Full node specific tasks:
- **TaskNodeIsSynching**: check if the node is synching blocks
- **TaskCelestiaDasCheckSamplesHeight**: check if the node is sampling new headers
- **TaskExporter**: export node metrics on prometheus

**Celestia** Validator node specific tasks:
- **TaskCelestiaBlockMissed**: check if the validator is missing blocks
- **TaskCelestiaNewProposal**: check if there are new governance proposals
- **TaskCelestiaPositionChanged**: check if the validator position has changed

We suggest adding the binary of the node to the PATH in order to benefit from all the monitoring features. 

## Telegram Bot Setup

In order to receive alerts on Telegram, you need to create a telegram bot and setup a new telegram group. The bot will send alerts there.<br>
Start the **`@BotFather`** bot on Telegram, then type `/newbot` to create a new bot and specify name and username.<br>
You should now have the **token**, which is required on a later step to install the monitor.<br>
Then, open a new Telegram group, **add the created bot** to it.<br>
You will need the chat id, and the easiest way to get it is to add `@MissRose_bot` to your group and then type `/id` in the chat group.<br>
During the installation, you will use the **id** and **token**. These parameters will be flagged respectively **<tg_chat_id>** and **<tg_token>**.

In order to differentiate channels for different notification severity, you can set the following fields in the configuration file:

```
infoLevelChatId =
warningLevelChatId =
errorLevelChatId =
```

## Install & Update

```bash 
curl -s https://raw.githubusercontent.com/openbitlab/srvcheck/main/install.sh | bash -s -- -t <tg_chat_id> <tg_token> -s <service_name> -a <validator_address> <optional_flags>
```

The install script can be customized with these flags (most of them are optional):

```
install --help
     --active-set <active_set_number> number of the validators in the active set (tendermint chain) [default is the number of active validators]
     --admin <@username> the admin telegram username that is interested to new governance proposals (tendermint)
 -a  --validator-address <address> enable checks on block production, governance proposals and other account related informations
 -b  --block-time <time> expected block time [default is 60 seconds]
     --branch <name> name of the branch to use for the installation [default is main]
     --endpoint <url:port> node local rpc address
     --git <git_api> git api to query the latest realease version installed
     --gov enable checks on new governance proposals (tendermint)
     --mount <mount_point> mount point where the node is installed
 -n  --name <name> monitor name [default is the server hostname]
     --rel <version> release version installed (required for tendermint chain if git_api is specified)   
     --signed-blocks <max_misses> <blocks_window> max number of blocks not signed in a specified blocks window [default is 5 blocks missed out of the latest 100 blocks]
 -s  --service <name> service name of the node to monitor [required]
 -t  --telegram <chat_id> <token> telegram chat options (id and token) where the alerts will be sent [required]
 -tl --telegram-levels <chat_info> <chat_warning> <chat_error> set a different telegram chat ids for different severity
 -v  --verbose enable verbose installation
 -e  --exporter <port> enable prometheus exporter on <port> (port optional, default 9001)"
```

#### A few examples of the installation with optional flags:

Install with `--git` flag to get alerts on new node releases (in this case [celestia-node](https://github.com/celestiaorg/celestia-node))

```bash 
curl -s https://raw.githubusercontent.com/openbitlab/srvcheck/main/install.sh | bash -s -- -t <tg_chat_id> <tg_token> -s <service_name> --git celestiaorg/celestia-node
```

Install for a **Monad** validator node (the validator address is the compressed SECP public key from monad-ledger-tail logs)

```bash
curl -s https://raw.githubusercontent.com/openbitlab/srvcheck/main/install.sh | bash -s -- -t <tg_chat_id> <tg_token> -s monad-ledger-tail -a <validator_secp_pubkey> -b 1 -n "Monad Validator"
```

Install with `--admin` and `--gov` flags to be tagged once new proposals are out

```bash 
curl -s https://raw.githubusercontent.com/openbitlab/srvcheck/main/install.sh | bash -s -- -t <tg_chat_id> <tg_token> -s <service_name> --admin @MyTelegramUsername --gov
```

Install for an **Octra** validator node (lite_node). The validator address is auto-detected from the node RPC (`octra_runtimeVersion`), but can be forced with `-a`; the node RPC is expected at `http://127.0.0.1:8080` (override with `--endpoint`). The node runs under PM2, so use the PM2 systemd unit (e.g. `pm2-octra`) as service name

```bash 
curl -s https://raw.githubusercontent.com/openbitlab/srvcheck/main/install.sh | bash -s -- -t <tg_chat_id> <tg_token> -s pm2-octra -b 10 -n "Octra Validator"
```

#### Update

```
pip3 install git+https://github.com/openbitlab/srvcheck.git@main --exists-action w --ignore-installed --break-system-packages
systemctl restart node-monitor
```


## Outcomes

The following screenshots represent the chat outputs when the monitor is triggered by predetermined events.

#### Celestia node detection and task activation

<img width=50% src="https://user-images.githubusercontent.com/49374667/230424648-11471db6-25fc-4cde-83c8-60778681b915.jpg" />

#### Daily stats

<img width=50% src="https://user-images.githubusercontent.com/49374667/230424699-42fdb043-e2d8-4a20-8e08-399d03893b9d.jpg" />

#### System usage charts (in the last month or since node setup)

<img width=75% src="https://user-images.githubusercontent.com/49374667/230424743-45776691-0442-46b2-a1db-ac9260b1f68d.jpg" />

## Configuration
Edit /etc/srvcheck.conf:

```
; telegram notifications 
[notification.telegram]
enabled = true
apiToken = 
chatIds = 
infoLevelChatId =
warningLevelChatId =
errorLevelChatId =

; a dummy notification wich prints to stdout
[notification.dummy]
enabled = true

; chain settings
[chain]
; name to be displayed on notifications
name = 
; chain type (e.g. "tendermint" | "substrate" | "monad" | "octra")
type = 
; systemd service name
service = 
; endpoint uri, if different from default
endpoint = 
; block time
blockTime =
activeSet = 
thresholdNotsigned = 
criticalThresholdNotsigned = 
blockWindow = 
; Github repository (org/repo)
ghRepository = 
; software version
localVersion = 
; validator address
validatorAddress = 
; mount point
mountPoint = 

; monad specific settings
[monad]
; systemd service name for monad-ledger-tail
ledgerTailService = monad-ledger-tail
; number of consecutive timeouts before alerting
timeoutThreshold = 5
; finalization lag threshold in milliseconds before alerting
finalizationLagThreshold = 5000

; task specific settings
[tasks]
; comma separated list of disabled tasks
disabled = TaskTendermintNewProposal
; enable auto recovery
autoRecover = true 
; Governance administrator (proposal voting, with @), optional
govAdmin =
; Prometheus exporter port
exporterPort =

; octra specific settings
[octra]
; minimum number of consensus peers before alerting
minConsensusPeers = 4
; consecutive checks (5 min apart) with voting disabled before alerting
votingDisabledChecks = 2
```

## Prometheus custom exporter: metrics
A custom exporter has been developed to export metrics related to Celestia node with a fixed scraping frequency of 15s, specifically the following metrics are exported:

| Name | Description | Type |
|--|--|--|
| peers_count | Number of peers connected to the node | Guage |
| node_height | Node height | Guage |
| network_height | Network height | Guage |
| out_of_sync_counter | Incremental value to indicate how many times the node result in syncing state | Counter |
| first_header | Height of the first processed header in the latest block range  | Guage |
| latest_header | Height of the latest processed header in the latest block range | Guage |
| finished_s | Processing time of the latest block range | Guage |
| errors | Number of errors encountered during the processing of the latest block range | Guage |

## Credits

Made with love by the [Openbitlab](https://openbitlab.com) team


## License

Read the LICENSE file.
