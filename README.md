# ATT&CK Mapper

ATT&CK Mapper matches text from threat reports to the attacker techniques listed in MITRE ATT&CK. It uses embedding search and cosine similarity to compare the report to each technique's description.

## Why I built it

Threat reports are often really long, and it can be hard to figure out what the attacker did and what to do next. Mapping a report to ATT&CK techniques by hand takes time, so this tool does a first pass.

## How to run it

**Step 1.** Install [Ollama](https://ollama.com/download), then pull the embedding model:

```
ollama pull nomic-embed-text
```

**Step 2.** Set up Python:

```
git clone https://github.com/reyatk/cyberthreat-mapper.git
cd cyberthreat-mapper
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Step 3.** Download MITRE's Enterprise ATT&CK data into `data/raw/`:

```
mkdir -p data/raw
curl -o data/raw/enterprise-attack.json https://raw.githubusercontent.com/mitre-attack/attack-stix-data/master/enterprise-attack/enterprise-attack.json
```

**Step 4.** Build the index, then search:

```
python src/step02_load_attack.py
python src/step03_embed_techniques.py
python src/step03_search.py "attacker created a scheduled task to run malware"
```

**Step 5.** Run the tests:

```
pytest
```

## Results

**Example:** "attacker created a scheduled task to run malware"

```
TOP 5 MATCHING TECHNIQUES:
  1. T1053.005  Scheduled Task                                score 0.801
  2. T1053      Scheduled Task/Job                            score 0.777
  3. T1053.002  At                                            score 0.772
  4. T1678      Delay Execution                               score 0.771
  5. T1543      Create or Modify System Process               score 0.729
```

The top result, T1053.005 (Scheduled Task), is correct. #2 is its parent technique, so it's also partly right. The scores are very close together, so the tool is better at narrowing down options than picking one exact answer.

Accuracy on a full test set: coming soon.

## What I'd change

Right now it returns the top 5 matches, and the scores are close. Next, I want to give those 5 to an LLM and have it pick the best one and explain why.

## What I learned

How embeddings work. They compare meaning instead of exact words, so "dump credentials" can still match a report that says "steal passwords."

## Data

Technique data comes from MITRE's [attack-stix-data](https://github.com/mitre-attack/attack-stix-data) repository.