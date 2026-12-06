# KokoroChat dialogue-act annotations

📄 **Paper:** [CounselTraj](https://arxiv.org/abs/2611.24168) ·
**Source:** [KokoroChat](https://github.com/UEC-InabaLab/KokoroChat)
([Qi et al., ACL 2025](https://aclanthology.org/2025.acl-long.608/))

📥 **Download:** [kokorochat_da.jsonl.gz](kokorochat_da.jsonl.gz)

This release contains **1,006 Japanese KokoroChat sessions** with dialogue-act
(DA) labels for both clients and counselors. These are the sessions paired with
the brief dialogues used to train the CounselTraj trajectory planner. They are
separate from the 10,964 synthetic Chinese dialogues in CounselTrajD.

## Annotation models

| Role | Annotation model | Tag inventory | Prompt |
| --- | --- | ---: | --- |
| Client | `gemini-3.1-flash-lite` | 14 | [Japanese client prompt](../prompts/client_ja.txt) |
| Counselor | `gemini-2.5-flash` | 11 | [Japanese counselor prompt](../prompts/counselor_ja.txt) |

The model names follow the CounselTraj paper. The two annotation tasks were
conducted at different stages. These are automatic annotations, rather than
human gold-standard labels.

## Contents and schema

The gzip file contains one UTF-8 JSON object per line:

| Field | Meaning |
| --- | --- |
| `id` | Original KokoroChat session ID |
| `dialogue` | Utterances in their stored order |
| `dialogue[].role` | `client` or `counselor` |
| `dialogue[].time` | Stored utterance timestamp, or `null` if unavailable |
| `dialogue[].utterance` | Stored Japanese utterance text, or `null` if unavailable |
| `dialogue[].tag` | Role-specific DA label, or `null` if missing |

There are **119,546 utterance entries**, of which **119,213 have a DA label**.
The source annotations have 333 missing labels (289 client, 44 counselor) and
112 client entries without utterance text. These values remain `null`; no labels
or text have been inferred to fill them. Utterance order, text, timestamps, and
available labels are preserved. The model-generated `think` explanations are
omitted.

To extract a trajectory, read the entries in order and keep each `(role, tag)`
pair whose `tag` is not `null`. All 1,006 resulting trajectories were checked
against the corresponding local trajectory-planner training pairs.
Counts, role-specific tag frequencies, model names, and the file's SHA256 are in
[manifest.json](manifest.json).

```python
import gzip
import json

with gzip.open("annotation/data/kokorochat_da.jsonl.gz", "rt", encoding="utf-8") as f:
    for line in f:
        session = json.loads(line)
        trajectory = [(m["role"], m["tag"]) for m in session["dialogue"]
                      if m["tag"] is not None]
```

## Source attribution and license

KokoroChat was created by Zhiyang Qi, Takumasa Kaneko, Keiko Takamizo,
Mariko Ukiyo, and Michimasa Inaba. This release adds DA labels to selected
KokoroChat sessions and omits annotation explanations and session-review fields.
The data are distributed under **CC BY-NC-ND 4.0**; the upstream license is
included in [LICENSES/CC-BY-NC-ND-4.0.txt](../../LICENSES/CC-BY-NC-ND-4.0.txt).
The repository's Apache-2.0 code license does not apply to these data.
Please cite both the KokoroChat and CounselTraj papers when using the annotations.
