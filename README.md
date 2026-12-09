# RecallGuard

RecallGuard checks a particular consumer product against individual U.S. Consumer Product Safety Commission (CPSC) recall notices. A retailer, inventory operator, or consumer can preserve which notices were checked, the matching details, and the official remedy at the time of assessment.

## Workflow

1. Register the manufacturer, product name, model number, batch or lot number, and one to three canonical notice URLs from the [CPSC recall directory](https://www.cpsc.gov/Recalls).
2. Call `assess` as the case owner. Each validator independently retrieves each notice and interprets its coverage. The contract checks that citations are present in the notice and copies the official remedy text for affected units.
3. Read the assessment by case ID and revision. To reassess, pass the latest revision and optionally append new notice URLs. Every prior notice is retrieved again and every prior assessment remains readable. The three-notice limit applies to the full source list for a case.

| Verdict | Meaning |
| --- | --- |
| `AFFECTED` | At least one submitted notice identifies the manufacturer and product and covers the model and batch. Batch coverage can also be established by an explicit statement that all units of the matching model are covered. |
| `NOT_AFFECTED` | Every submitted notice identifies the manufacturer and product and explicitly excludes the unit by model or batch, including through an exhaustive list or range. |
| `INSUFFICIENT_EVIDENCE` | The submitted notices do not establish either result. This includes missing identifiers in a notice, uncertainty about eligibility, unreadable pages, and invalid model responses. |

The assessment covers only the submitted notices and is never proof of product safety. The contract checks individual English-language CPSC notice URLs with the `/Recalls/<year>/<slug>` path. The supported format uses the CPSC notice article and its labeled fields. A change to that page layout can yield `UNRECOGNIZED_NOTICE`. Batch numbers and serial numbers represent different identifiers unless the notice explicitly equates them.

## Methods

| Method | Result |
| --- | --- |
| `register_product(manufacturer, product_name, model_number, batch_number, official_source_urls)` | Creates a case at revision 0 and returns its ID. Each identifier is a printable string of 1–120 characters. |
| `assess(case_id, expected_revision, additional_source_urls)` | The owner records a new assessment. Pass an empty list to refresh the existing notices. A stale revision or duplicate URL is rejected. |
| `get_case(case_id)` | Returns the unit identifiers, owner, source list, and latest revision. |
| `get_assessment(case_id, revision)` | Returns the historical assessment, timestamp, verdict, and source-by-source status, reference, date, matching criteria, evidence quotes, and applicable official remedy. |

## Usage

Deploy [recall_guard.py](contracts/recall_guard.py) in [GenLayer Studio](https://studio.genlayer.com) with no constructor arguments. The calls below use the official BlendJet notice. Replace the illustrated batch with the unit's actual batch. The notice uses a serial-number checker, so a batch alone cannot establish eligibility.

```python
url = (
    "https://www.cpsc.gov/Recalls/2024/"
    "BlendJet-Recalls-4-8-Million-BlendJet-2-Portable-Blenders-Due-to-Fire-and-Laceration-Hazards"
)
register_product("BlendJet Inc.", "BlendJet 2 Portable Blenders", "BlendJet 2", "001", [url])
assess(1, 0, [])
get_assessment(1, 1)
assess(1, 1, [])
get_assessment(1, 2)
```

The case counter starts at 1 for a fresh deployment. Use the returned case ID for subsequent calls.

## Why GenLayer

A recall notice can describe multiple models, batches, and eligibility conditions in prose. GenLayer lets validators independently fetch the live official notice and interpret those conditions before recording a result. The custom Equivalence Principle compares the per-notice verdict, structured matching statuses, recall reference, date, and applicable remedy. Validators check the leader’s quoted evidence against their own copy of the notice and can choose different supporting excerpts. Evidence and submitted identifiers enter the prompt as bounded untrusted data. A failed fetch or invalid response cannot create a negative verdict. State changes occur after the non-deterministic block. [GenLayer Equivalence Principle](https://docs.genlayer.com/developers/intelligent-contracts/equivalence-principle)

## Tests

Use Python 3.12 or later. The requirements pin the official GenLayer testing suite. Set the runner version below to reproduce the package bundle used for verification.

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
GENVM_VERSION=v0.6.0-rc19 python -m pytest -q tests
```

The Direct Mode tests exercise affected and explicitly excluded lots, ambiguous coverage, source outages and browser rendering, fabricated citations and remedies, malicious URLs, access control, historical reads, and agreement or disagreement between re-executed validator callbacks.

## Verified results

On December 9, 2026, **23 Direct Mode tests passed** with `genlayer-test 0.30.2`. StudioNet verification used `genlayer-py 0.19.2` and the current GenVM contract runner pinned in the source. The deployment and the writes below finalized successfully.

| StudioNet record | Verified value |
| --- | --- |
| Contract | [`0xF52B7b223c8b8690caEF94D0E98c3af81d2fcDC6`](https://explorer-studio.genlayer.com/address/0xF52B7b223c8b8690caEF94D0E98c3af81d2fcDC6) |
| Deployment | [`0xe6dbf5bfc5d47554844f3293fe8c969541f229ed5d57379029608796a82c8e25`](https://explorer-studio.genlayer.com/tx/0xe6dbf5bfc5d47554844f3293fe8c969541f229ed5d57379029608796a82c8e25) |
| Register product | [`0x26b57966b07efbcd35e21649470df6a92c782edc50254bd5355ce22ee6129ab8`](https://explorer-studio.genlayer.com/tx/0x26b57966b07efbcd35e21649470df6a92c782edc50254bd5355ce22ee6129ab8) |
| Assess revision 1 | [`0x9c74c63b85284d8e78c490ecdf85feb15a9aa8502b1393b91bc1599f19ec509a`](https://explorer-studio.genlayer.com/tx/0x9c74c63b85284d8e78c490ecdf85feb15a9aa8502b1393b91bc1599f19ec509a) |
| Reassess revision 2 | [`0x2475de4bc62191180f842fc9e5e221f0e4529f53287499445c9b354c6a27d829`](https://explorer-studio.genlayer.com/tx/0x2475de4bc62191180f842fc9e5e221f0e4529f53287499445c9b354c6a27d829) |

Both finalized reads returned `INSUFFICIENT_EVIDENCE` with the official recall reference `24-069` and an unknown batch match. Revision 1 remained readable after the second assessment. [Official BlendJet notice](https://www.cpsc.gov/Recalls/2024/BlendJet-Recalls-4-8-Million-BlendJet-2-Portable-Blenders-Due-to-Fire-and-Laceration-Hazards)

Two additional finalized checks used Breville pressure cooker model `BPR600XL`. Batch `1300` returned `AFFECTED` and quoted CPSC’s instructions to stop using the cooker and contact Breville for a replacement sealing gasket and updated instructions. Batch `1530` returned `NOT_AFFECTED` for the submitted notice, which specifies batches 1235 through 1529. [Official Breville notice](https://www.cpsc.gov/Recalls/2016/Breville-Recalls-Pressure-Cookers)

| StudioNet record | Verified value |
| --- | --- |
| Register batch 1300 | [`0x1107d0df311b1923c53f1de15978945e56e69016ed1178bf47466dacde5c8249`](https://explorer-studio.genlayer.com/tx/0x1107d0df311b1923c53f1de15978945e56e69016ed1178bf47466dacde5c8249) |
| Assess batch 1300 | [`0x0ab3e9e798c448604780ff4fa136cfb2b41a865f4c9785b4d4d7cdd980153951`](https://explorer-studio.genlayer.com/tx/0x0ab3e9e798c448604780ff4fa136cfb2b41a865f4c9785b4d4d7cdd980153951) |
| Register batch 1530 | [`0xa4dbba8a5a4c6ccd5380535f18c5a818530754f5d1e3c19e6ebdfbdfc1898a94`](https://explorer-studio.genlayer.com/tx/0xa4dbba8a5a4c6ccd5380535f18c5a818530754f5d1e3c19e6ebdfbdfc1898a94) |
| Assess batch 1530 | [`0x784d6c7d0591c07d602d63fac0d577fb3876bfc0d35f2796cc85f4a896dd72eb`](https://explorer-studio.genlayer.com/tx/0x784d6c7d0591c07d602d63fac0d577fb3876bfc0d35f2796cc85f4a896dd72eb) |
