# Poker44-gen17-ftdate-6

Minimal release repository for Poker44 miner runtime scoring.

This repository is a standalone miner variant prepared for gen17 benchmark-supervised date-holdout fine-tuned rollout based on pre-6.

## Quick start

```bash
git clone https://github.com/tomkaba/poker44-miner-gen17-ftdate-6.git
cd poker44-miner-gen17-ftdate-6
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

## Run Miner

```bash
python neurons/miner.py
```

or legacy wrapper:

```bash
./start_miner.sh HOTKEY_ID[,HOTKEY_ID2,...]
```

## Implementation

- Scorer entrypoint: poker44/miner_heuristics.py
- Frozen artifact scorer: models/score_chunk.py
- Entry point: neurons/miner.py
- Hand model: models/hand_model.npz
- Benchmark-supervised date-holdout chunk aggregator model: models/chunk_aggregator_model.npz
- Frozen feature extractor: models/feature_extractor_frozen.py

Base release lineage: gen17 pre-6 mild-sharp benchmark-supervised date-holdout fine-tune.

Manifest implementation SHA256 is computed from:

- models/hand_model.npz
- models/chunk_aggregator_model.npz
- models/score_chunk.py
- models/feature_extractor_frozen.py
- neurons/miner.py
- poker44/miner_heuristics.py
- runtime files tracked in repository
