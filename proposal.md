# Thinker: A Privacy-Preserving Evaluation Subnet for Reasoning Models

*White Paper*

## Abstract

Thinker is a Bittensor subnet where miners improve a shared base language model
with compact LoRA adapters. Validators evaluate those adapters on reasoning
tasks, compare their performance, and reward the strongest eligible model.

The system is designed to protect miners' work during submission and
evaluation. Models are stored in encrypted form, and access is limited to the
subnet owner and the validators selected by the miner. Other miners do not gain
access to submitted models, so participation does not expose one miner's model
to competing miners through the protocol.

Thinker combines a lower-cost qualification stage with a larger full
evaluation. Its scoring system considers correctness first, then rewards models
that solve problems efficiently. Shared and validator-specific problems are
combined to support both consistent comparison and resistance to benchmark
overfitting.

## 1. Vision

Thinker's central AI goal is to train models that think less while preserving
their performance. Many reasoning models improve accuracy by generating long
chains of thought, but additional reasoning tokens also increase latency and
inference cost. More thinking is not always better thinking.

The subnet encourages miners to move toward a better efficiency frontier: keep
the answer quality of a strong reasoning model, or improve it, while using fewer
tokens to reach the result. "Think less" does not mean guessing or skipping the
work needed to solve a problem. Incorrect answers are penalized first, and
conciseness is rewarded only when the answer remains correct.

Through repeated training and evaluation, miners develop LoRA adapters that
teach the shared base model when extended reasoning is useful and when a shorter
path is enough. The desired outcome is a model that remains capable on difficult
math, long-context, and reasoning tasks while responding faster and using less
compute.

Thinker is built around four principles:

1. **Preserve capability.** Efficiency gains must not come from sacrificing
   correctness or avoiding difficult problems.
2. **Reduce unnecessary reasoning.** Among correct models, prefer the one that
   reaches the answer with fewer completion tokens.
3. **Generalize across reasoning tasks.** Improvements should hold across math,
   long-context understanding, and multiple-choice reasoning rather than one
   narrow benchmark.
4. **Learn through competition.** Continuous miner training and validator
   feedback push the shared model toward better quality per unit of inference
   compute.

## 2. Participants and Access Rights

| Participant | Role and access |
| --- | --- |
| Miner | Trains and submits a LoRA adapter. A miner can access its own model but does not receive access to models submitted by other miners. |
| Validator | Evaluates models for which the miner has selected that validator as a recipient. |
| Subnet owner | Has authorized access to submitted miner models for oversight, audit, and recovery. |
| Bittensor network | Records submission references and receives validator weights. |
| Hugging Face | Stores encrypted model submissions and shared evaluation data. |
| W&B | Receives evaluation and operational telemetry. It does not decide scores or weights. |

The access policy is intentionally simple:

- the submitting miner knows its own model;
- the subnet owner and miner-selected validators have the right to access the
  submitted model for evaluation and oversight;
- validators not selected by the miner cannot directly open the submission;
  and
- other miners cannot use the protocol to learn or download the plaintext model
  of another miner.

```mermaid
flowchart LR
    M["Miner"] -->|"encrypted model"| S["Public storage"]
    M -->|"submission reference"| C["Bittensor"]
    C --> V["Selected validators"]
    S --> V
    S --> O["Subnet owner"]
    V -->|"evaluation weights"| C
    V -->|"telemetry"| W["W&B"]
    X["Other miners"] -.->|"no model access"| S
```

## 3. System Overview

Thinker keeps large model files off chain and uses Bittensor for coordination.
The public chain stores a compact reference to each submission and information
that allows validators to verify that the downloaded encrypted model is the one
the miner committed.

The submission lifecycle is:

1. The miner prepares a compatible LoRA adapter.
2. The miner chooses one validator, several validators, or all available
   validators.
3. The model is encrypted for the authorized recipients and uploaded to public
   storage.
4. A compact submission reference is published on Bittensor.
5. After the maturity period, selected validators verify and evaluate the
   model.
6. Each validator selects a round winner and submits weights.

This division keeps the chain small while ensuring that publicly stored files
do not reveal model contents to competing miners or the general public.

## 4. Miner Submission

### 4.1 Model requirements

A submission contains a LoRA configuration and adapter weights for the subnet's
shared base model. The submission process checks compatibility and reasonable
resource limits before the model is accepted. Invalid, unsupported, or unsafe
model packages are rejected.

Validators fingerprint the complete canonical adapter configuration and every
tensor's name, data type, shape, and bytes. An adapter that exactly matches one
already attributed to another miner is rejected. Approximate similarity is not
used for automatic rejection.

### 4.2 Validator selection

The miner sees the validators currently available to receive encrypted models
and must make an explicit choice. The miner may enter a single validator UID, a
comma-separated list, or `all`.

There is no default validator choice. Blank or invalid interactive input is
rejected and the miner is asked again. Automated submissions must provide the
choice with `--validator-uids`.

### 4.3 Protected publication

The model is encrypted before upload. Public storage therefore contains an
encrypted submission rather than a readable adapter. Bittensor records the
submission reference and verification information, allowing validators to
detect a missing, corrupted, or replaced upload.

A new or replacement submission must mature before evaluation. The default
delay is six subnet epochs, approximately eight hours under the production
tempo. Replacing a submission restarts this waiting period.

## 5. Evaluation Design

### 5.1 Qualification

Qualification is a lower-cost evaluation applied to accepted models. By
default, it uses 25 multiple-choice reasoning problems. Five allow the model to
reason before answering, while twenty require a direct answer.

Qualification ranks the available miners. The top candidates advance to full
evaluation, and recent champions may remain eligible so that one unusually
difficult qualification batch does not immediately remove a strong model.

### 5.2 Full evaluation

Full evaluation uses a broader reasoning workload. The current defaults are:

- 20 generated math problems; and
- 50 retrieval-backed long-context question-answering problems.

The frozen base model answers the evaluation batch first. Each miner then
answers the same problems under comparable limits. This makes the score a
measure of improvement over the common baseline rather than an isolated test
result.

### 5.3 Shared and validator-specific problems

Each evaluation combines two types of problems:

- **Shared problems** are derived from data provided consistently to validators.
  They reduce large differences between validators caused by random batch
  difficulty.
- **Validator-specific problems** are generated from local randomness. They
  make the full test set less predictable and harder to overfit.

By default, half of an eligible batch is shared and half is validator-specific.
If shared evaluation data is temporarily unavailable, validators continue with
their local problem generation rather than stopping the round.

```mermaid
flowchart TD
    A["Verify submitted model"] --> B{"Valid and mature?"}
    B -->|"no"| R["Reject from round"]
    B -->|"yes"| Q["Qualification"]
    Q --> S["Select leading miners"]
    S --> F["Full evaluation"]
    F --> H["Combine current and historical performance"]
    H --> W["Choose round champion"]
    W --> C["Submit Bittensor weights"]
```

## 6. Scoring and Rewards

### 6.1 Correctness comes first

Every problem is scored by comparing the miner with the frozen base model. Let
`T_miner` be the miner's completion-token count and `T_base` be the base model's
completion-token count.

| Result | Exact reward |
| --- | --- |
| Miner is incorrect | `-1.0` |
| Miner is correct and the base model is incorrect | `+1.0` before the peer-efficiency adjustment in Section 6.2 |
| Miner and base model are both correct | `1 - (T_miner / max(1, T_base))` |
| Long-context model selects `no information` | `0.0` |

When both models are correct, a miner using half as many tokens as the base
model receives `0.5`. Equal token counts receive `0.0`. A miner using more
tokens than the base model receives a negative score. For example, if
`T_base = 100`, then a correct miner using `40` tokens receives:

```text
reward = 1 - (40 / 100) = 0.60
```

This approach prevents short but incorrect answers from being rewarded. A model
must first solve the problem; efficiency matters only after correctness has
been established.

### 6.2 Efficiency among correct miners

When several miners correctly solve a problem that the base model misses, the
validator compares the length of those correct completions. The shortest
correct completion receives the highest reward, the longest receives the
lowest, and answers in between receive proportional rewards.

For correct miners on the same problem, let `T_min` and `T_max` be the shortest
and longest completion lengths. The adjusted reward is:

```text
reward = 1 - ((T_miner - T_min) / (T_max - T_min))
```

If only one miner is correct, it receives the full reward. If all correct miners
use the same number of tokens, each receives `1.0`. Incorrect answers are not
included in this efficiency comparison and keep their `-1.0` reward.

For example, if three correct miners use `20`, `30`, and `50` tokens, their
rewards are:

| Completion tokens | Reward |
| ---: | ---: |
| `20` | `1.00` |
| `30` | `0.67` |
| `50` | `0.00` |

### 6.3 Balanced batch score

Problem rewards are grouped by task and difficulty before being combined. Math
problems are divided into difficulty bands, while long-context and
multiple-choice problems have their own groups. The validator averages within
each group and then combines the group results.

With `N_d` problems in group `d`, the group and overall scores are:

```text
group_score(d) = sum(problem rewards in d) / N_d
overall_score  = sum(group scores) / number of populated groups
```

Math uses `4` difficulty bands by default. Each populated band has equal weight
in the overall score, regardless of how many questions it contains.

This prevents a large number of easy questions from overwhelming performance on
harder or less frequent tasks. A miner must also have enough valid results in
the required groups to remain eligible.

### 6.4 Stable ranking across rounds

Qualification and full-evaluation scores can be blended with recent compatible
results for the same model. With the current defaults, qualification ranking
uses:

```text
qualification_rank = 0.70 * current_qualification_score
                   + 0.30 * previous_full_evaluation_score
```

The top `10` qualification miners advance by default. A new model without a
previous full-evaluation score uses its current qualification score directly.

After full evaluation, the final score is:

```text
final_score = 0.80 * current_full_evaluation_score
            + 0.20 * previous_full_evaluation_score
```

Without previous history, the current full-evaluation score is used unchanged.
For miners that do not advance, the displayed qualification-only score is
confidence-scaled:

```text
confidence = min(1, qualification_problem_count / full_problem_count)
displayed_score = qualification_rank * confidence
```

Under the default `25` qualification and `70` full-evaluation problems,
`confidence = 25 / 70 = 0.3571`.

This reduces large ranking swings caused by one unusually easy or difficult
batch without allowing old performance to dominate new evidence.

### 6.5 Weight allocation

Thinker uses winner-take-all weights. Among valid full-evaluation candidates,
the miner with the highest final score becomes that validator's round champion
and receives weight `1.0`. Other scored miners receive weight `0.0` for that
round. Ties are resolved consistently so validators can reproduce their own
decision process.

## 7. Fairness and Operational Safeguards

The protocol includes several safeguards around evaluation:

- Submissions are checked before inference and rejected when invalid.
- New models wait through a maturity period before competing.
- Shared problems improve consistency between validators.
- Validator-specific problems preserve unpredictability.
- Difficulty balancing reduces the influence of oversized easy categories.
- Recent performance smooths noisy round-to-round changes.
- Unchanged models that repeatedly fail to advance may be paused until the
  miner submits a new adapter.
- Evaluation telemetry is recorded for transparency and debugging but does not
  independently control weights.

## 8. Privacy and Trust Boundaries

Thinker protects model submissions from public disclosure and from access by
other miners. The intended guarantees are:

- public storage contains encrypted models;
- other miners cannot access the plaintext models of competitors through the
  protocol;
- selected validators may access models they are authorized to evaluate;
- the subnet owner may access submitted models for oversight and recovery; and
- public submission references can be checked against downloaded files.

These protections have practical limits. An authorized owner or validator sees
the model during legitimate use and must be trusted to handle it responsibly.
Public storage availability remains an external dependency, and a public
repository name may reveal the account that published a submission even though
the model itself is encrypted. Validator evaluation is also an off-chain
process, so validators may produce somewhat different results from their
validator-specific problems.

## 9. Current Evaluation Defaults

The values below describe the current configuration and may change as the
subnet evolves.

| Setting | Default |
| --- | ---: |
| Submission maturity | 6 epochs |
| Shared portion of an eligible batch | 50% |
| Qualification multiple-choice problems | 25 |
| Qualification problems with thinking | 5 |
| Full-evaluation math problems | 20 |
| Full-evaluation long-context problems | 50 |
| Qualification candidates advancing | 10 |
| Math difficulty bands | 4 |

## 10. Conclusion

Thinker provides a protected marketplace for reasoning-model improvements.
Miners can submit models without exposing them to other miners, while the owner
and selected validators retain the access required to operate, evaluate, and
oversee the subnet.

The evaluation system rewards more than raw accuracy. It measures improvement
over a shared base model, recognizes efficient correct reasoning, balances
performance across problem groups, and uses historical results to reduce noise.
Qualification controls evaluation cost, and full evaluation determines a clear
round champion for weight allocation.

The result is a practical framework for encouraging useful reasoning advances
while protecting miner contributions and keeping the evaluation process clear.
