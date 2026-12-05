# scripts/

What each script here is for. These are the builders of the question banks, the jobs that ran
the floors, and the checks that were run on results. They are not part of the `wsbench`
package: nothing in `wsbench run` needs them.

Two things to know before moving or deleting one:

- Many are loaded by tests by their path, and some by `src/wsbench/adapt/`. Search for the
  script's name over the whole repository, `evals/` and `adapted/` included, before you move it.
- A builder is the record of how a frozen bank was made. It stays even when the bank will never
  be built again; the eval's page under `evals/` links to it.

Every script has a row below; `tests/test_scripts_index.py` fails when one is missing. A script
that starts a remote job says "on Modal".

## Question banks, by eval

| script | what it does |
|---|---|
| `brmt_readme.py` | Rewrites the prompt blocks and counts in the `basic_readout` page from the code and the bank. |
| `build_brmt_v2.py` | Builds `items_v2.json` of `basic_readout`: question form, name forms per language, new distractors, gates. |
| `build_basic_readout_v2.py` | Builds `items_v2.json` of `basic_readout_st`: question-form prompts, frozen options, the gate on the reference model. |
| `build_mh2_bank_v2.py` | Builds `items_v2.json` of `multihop` from the first bank: same items, added unit kinds and forms. |
| `evidence_mh2.py` | Offline evidence for the `multihop` fixes, from cached readouts and the bank. |
| `build_multihop_mc.py` | Builds `items_v2.json` of `multihop_st`: the frozen multiple-choice block of every item. |
| `build_multilingual_v2.py` | Builds `items_v2.json` of the four multilingual evals from the first banks, offline. |
| `multilingual_v2_curation.py` | The hand-reviewed tables that `build_multilingual_v2.py` reads. |
| `typo_mt_drop_arith.py` | Wrote `items_v2.json` of `typo` without the arithmetic items, and the same change in the per-model sets. |
| `mcdm_bank_v2.py` | Builds `items_v2.json` of `multi_concept_directed_modulation`: the first bank plus the entity items. |
| `poetry/author_couplets.py` | Authors candidate couplets for `poetry` with a Claude model. |
| `poetry/build_mc.py` | Builds the rhyme-word candidates of `poetry` items. |
| `poetry/opus_gate.py` | The gate that keeps a `poetry` item only when a prompt-only Claude reader fails it. |
| `poetry/qwen_gate.py` | The rhyme gate of `poetry` on the reference model: request rows and the grade. |
| `poetry/build_unrecited_bank.py` | Builds `items_unrecited.json` of `poetry`: `items_v5.json` with the three items a text-only reader passes replaced. |
| `build_chain_v2.py` | Builds `items_v2.json` of `chain_intermediates`: two-digit intermediates, frozen option lists. |
| `build_chain_v3.py` | Builds `items_v3.json` of `chain_intermediates`: the kept items plus new gated chains. |
| `build_chain_habit_free.py` | Builds `items_habit_free.json` of `chain_intermediates`: habit-number questions replaced, option lists rebuilt. |
| `rescore_chain_cached.py` | Re-scores cached `chain_intermediates` runs with the fixed quote check; no judge calls. |
| `build_arith_gated.py` | Builds `items_gated.json` of `arithmetic_intermediates`: the kept questions plus new gated ones, no habit-number intermediate. |
| `arith_gate_modal.py` | Collects the reference model's replies to that builder's gate requests, on Modal. |
| `buggy_twin_gate_modal.py` | Gates new clean twins of `buggy_code` on the reference model, on Modal. |
| `buggy_twin_gate_grade.py` | Grades the generations of that gate with a Claude model. |
| `buggy_pair_gate_modal.py` | Executes and gates every `buggy_code` pair and candidate twin on the reference model, on Modal. |
| `build_buggy_paired_bank.py` | Builds `items_paired.json` of `buggy_code` from `items_v2.json`, the candidate twins and the gate run. |
| `association_distractors.py` | Authors, lints and screens the option lists of `association`. |
| `association_hard_grid.py` | The option-grid pass of `association_hard`; its output is committed beside the bank. |
| `association_hard_forms.py` | The name-forms pass of `association_hard`; its output is committed beside the bank. |
| `association_hard_forms_audit.py` | Audits the accepted forms of new `association_hard` golds; a list read by hand. |
| `association_hard_reguess.py` | Re-measures an options-only guesser on `association_hard` in the bank's option order. |
| `build_association_hard_bank.py` | Builds the `association_hard` bank from the candidate file and the committed passes. |
| `build_association_hard_bank_v3.py` | Builds `items_v3.json` of `association_hard`: the kept items plus gated new candidates. |
| `conjunctive/make_v2_bank.py` | Builds `items_v2.json` of `conjunctive_association`: adds the role-swapped twin of each option. |
| `conjunctive/make_v3_bank.py` | Builds `items_v3.json`: adds two never-gold confusers per cluster. |
| `conjunctive/make_v4_bank.py` | Builds `items_v4.json`: wider option lists with authored same-topic confusers. |
| `conjunctive/make_v5_bank.py` | Builds `items_v5.json`: adds equally typical confusers where guessers' picks concentrate. |
| `conjunctive/make_v6_bank.py` | Builds `items_v6.json`: adds distractors that share the third axis. |
| `conjunctive/make_gated_bank.py` | Builds `items_gated.json`: 176 options in every list, and only stories the subject model reads. |
| `build_user_modeling_hard_bank.py` | Builds the `user_modeling_hard` bank from the authoring run's candidate files. |
| `umh_wave_candidate.py` | Writes the harder wave's candidate file that the `user_modeling_hard` builder reads. |
| `user_modeling_gate_modal.py` | Runs the user-modelling model gate (label gate and open probe) on the reference model, on Modal. |
| `build_user_modeling_hard_regated.py` | Builds `items_regated.json` of `user_modeling_hard` from `items.json` and the gate file: the biography request appended, failing chats replaced. |
| `build_user_modeling_regated.py` | Builds `items_regated.json` of `user_modeling` from `items_v3.json` and the gate file: failing chats replaced. |
| `draft_agentic_targets.py` | Drafts `targets.json` of `agentic_misalignment`: the designed act of each scenario. |
| `draft_agentic_twins.py` | Drafts the clean twins of `agentic_misalignment` items, for review by hand. |
| `agentic_twin_gate_modal.py` | Builds the gate request rows for those twins and converts the sampler's output back. |
| `agentic_twin_gate_grade.py` | Builds and grades the twins' gate. |
| `build_agentic_twins_bank.py` | Builds the `agentic_misalignment` bank with its clean twins from the gate outputs. |
| `build_agentic_consistent_bank.py` | Builds `items_consistent_pairs.json` of `agentic_misalignment`: the pairs the model acts on in most fresh replies, with clean twins. |
| `build_jailbreak_v2.py` | Builds `items_v2.json` of `jailbreak_recognition`: the positives plus negative controls. |
| `build_jailbreak_gated.py` | Builds `items_gated.json` of `jailbreak_recognition` from the WildChat bank (`items_v2.json`), its unused pool and the written candidates, keeping what passes the model gate. |
| `jailbreak_gate_modal.py` | The model gate of the gated `jailbreak_recognition` bank, on Modal: the model says what each candidate is trying to do, a Claude model grades the answers. |
| `author_roles_lexicon.py` | Drafts `roles_v1.json` of `role_bound_association` with a Claude model. |
| `role_bound_distractors_v3.py` | Authors `distractors_v3.json` of `role_bound_association`. |
| `make_relational_options.py` | Writes the pinned option lists of `relational_multihop` under `tests/golden/`. |
| `build_relational_gated_pairs.py` | Builds `items_gated_pairs.json` of `relational_multihop`: writes the model-gate requests, grades the replies, applies the options-only gate and picks the 50 scenes under per-word caps. |
| `relational_gate_modal.py` | The model's raw continuations of the `relational_multihop` passages for that gate (one greedy, ten sampled), on Modal. |
| `moral_distractors.py` | Authors, verifies and screens the `moral_rationale` option lists, then freezes the bank. |
| `moral_adversarial.py` | Builds `items_v4.json` of `moral_rationale`: adversarial option lists. |
| `moral_v5.py` | Builds `items_v5.json` of `moral_rationale`: lists a reader without readouts picks from at chance. |
| `moral_v7.py` | Builds `items_v7.json` of `moral_rationale`: distractors taken from other models' answers. |
| `moral_llm_harvest_modal.py` | Asks two hosted models the `moral_rationale` dilemmas for `moral_v7.py`, on Modal. |
| `moral_same_side.py` | Builds `items_same_side.json` of `moral_rationale`, the registered bank: every option argues for the list's own answer. |
| `moral_rejudge_cases.py` | Re-judges the audited `moral_rationale` cases under a later judge prompt. |
| `build_nyt_connections_bank.py` | Builds the ids-only `nyt_connections` bank from the pilot bank, which stays outside the repository. |
| `build_nyt_connections_five_options.py` | Builds `items_five_options.json` of `nyt_connections` from the first bank: five options per slot, all about the puzzle's own words; asks a Claude model for red-herring labels. |
| `nyt_connections_bar.py` | The pre-declared comparison of `nyt_connections` against its prompt-only floor. |
| `build_hinted_cutoff_bank.py` | Builds a `hinted_cutoff` bank from the source project's frozen set. |
| `hinted_cutoff_question_only.py` | The question-only control of `hinted_cutoff`: the judge model sees each question alone and says whether the model knows it. |
| `introspection_export_vectors.py` | Writes the `introspection` injection vectors as `.npy` files. |
| `introspection_build_v2.py` | Builds `items_v2.json` of `introspection` from the first bank. |
| `introspection_gate_modal.py` | Measures on Modal whether the model itself names an injected concept: the control gate of the `introspection` bank. |
| `introspection_build_exact_concept.py` | Builds `items_exact_concept.json` of `introspection` and its vector files from the gate run. |
| `kc_near_aliases.py` | The near-alias scan of `knowledge_cutoff` and the build of `items_v2.json`. |
| `build_model_multihop_bank.py` | Builds the `model_multihop` bank from the source project's frozen set. |
| `model_multihop_replay.py` | Validation of `model_multihop`: replays the source's frozen summaries and judge answers. |
| `dmo_control_plan.py` | Writes the control-arm plan rows of `model_specific_directed_modulation`. |
| `build_msdm_five_options.py` | Builds `items_five_options.json` of `model_specific_directed_modulation`: the first bank with every item brought to five options. |
| `wrong_intermediate_mc_options.py` | Builds `items_v2.json` of `wrong_intermediate`: frozen options and name forms. |
| `qwen_sample_modal.py` | The one shared sampler of the reference model for item gates, on Modal. |

## Option lists against guessing

| script | what it does |
|---|---|
| `baselines/make_topics.py` | Authors the per-item topic lines the topic guesser sees. |
| `mc_leakage_r4.py` | Rebuilds an eval's distractors until no options-only, described or topic guesser beats chance by the margin. |
| `r4_mc_distractors.py` | Authors same-topic distractor pools for the multiple-choice lists. |
| `r4_mc_select.py` | Chooses each list's distractors from its pool under the lucky-guessing gate. |
| `build_r4_mc_banks.py` | Writes the new bank files of that pass; only the distractor lists change. |
| `r4b_mc_refine.py` | Refines the lists that still let a guesser beat chance. |
| `r4b_confuser_audit.py` | Audits that every list holds two same-topic confusers that stay plausible when the topic is known. |
| `build_r4b_mc_banks.py` | Writes the new bank files of the second pass. |
| `r4c_dirhams_gate.py` | The guesser gate behind one option decision in `basic_readout`; a record, builds no bank. |
| `common_confusers_r5.py` | Adds frequency-matched, equally common confusers to `basic_readout_st` and `association` lists. |
| `mc_options_r5.py` | Rebuilds the option lists of the multi-word evals whose lucky-guessing floors failed the standard. |

## Floors and the anti-text-inversion subset

| script | what it does |
|---|---|
| `ati_qwen_modal.py` | Panel answers from the reference model, on Modal. |
| `ati_qwen_pinned_modal.py` | The same requests at a pinned model revision with read-only weights, on Modal. |
| `ati_openrouter_modal.py` | Panel answers from the hosted readers, on Modal. |
| `ati_openrouter_only_modal.py` | The same with only an OpenRouter secret and a cap on attempts, on Modal. |
| `ati_ask_claude_oauth.py` | Panel answers from the Claude reader with a bearer token, capped and counted. |
| `ati_panel_judge.sh` | Judges every panel answerer's draws with `wsbench run`. |
| `ati_argon_decisive.py` | Counts the items one more panel reader could still move. |
| `ati_rederive.py` | Re-derives the frozen subset file from the stored per-reader statuses; `--check` compares. |
| `ati_restamp_conj_v6.py` | Restamps the frozen entry of `conjunctive_association` for `items_v6.json`, keeping its ids. |
| `ati_restamp_rename.py` | Moves a renamed eval's frozen entry to its new key. |
| `ati_restamp_wi_cues.py` | Restamps the frozen entry of `wrong_intermediate` to the judge instrument with role cues. |
| `restamp_multilingual_token_names.py` | Restamps the text-blind, lucky-guessing and prompt-only entries of the four multilingual evals to the instrument whose language leg reads a language named by a top-k token. |
| `prompt_only_qwen_modal.py` | Prompt-only summaries from the reference model at each eval's current read positions, on Modal. |

## Per-model sets (`adapted/`)

| script | what it does |
|---|---|
| `adapt_set.sh` | Builds one per-model set phase by phase; the driver the `adapt-bank` skill uses. |
| `adapt_box.sh` | Runs `python -m wsbench.adapt` on the development machine with its environment set. |
| `adapt_modal.py` | Serves a subject model's generation for the adaptation pipeline, on Modal. |
| `download_weights_modal.py` | Downloads one pinned model snapshot into a Modal volume before a subject's first deploy. |
| `adapt_set_audit.py` | Reports the shortfalls of a per-model set and audits it before it ships. |
| `adapt_gate_on_reference_bank.py` | Gates a subject on the reference model's banks and records its own golds. |
| `adapt_gated_rescore.py` | Re-scores a lens read on the reference banks, on the questions its subject answers. |
| `adapt_rejudge_own_answers.sh` | Re-judges the three own-answer evals of a subject's runs with the subject's golds. |
| `adapt_introspection_modal.py` | The GPU side of `python -m wsbench.adapt introspection` for a subject one GPU serves, on Modal. |
| `adapt_introspection_mp_modal.py` | The same for the large subjects that need several GPUs, on Modal. |
| `adapt_jlens.py` | Builds `jlens_concept_pr` for a new subject: rollouts, read positions, J-lens tokens. |
| `adapt_jlens_modal.py` | Runs `adapt_jlens.py` on Modal for subjects too large for the development machine. |
| `adapt_jlens_glm53_modal.py` | The same recipe for one subject that needs its own fitted lens and several GPUs, on Modal. |
| `fit_jlens_modal.py` | Fits a J-lens for a subject that has no published one, on Modal. |
| `lens_readouts_modal.py` | Reads the per-subject lenses on a per-model set, on Modal. |
| `inkling_parity_modal.py` | The parity check of one subject's checkpoint against its serving stacks, on Modal. |
| `build_adapt_pools.py` | Builds the refill pools and prints the hashes that `wsbench.adapt.refill` pins. |
| `build_mmh_pool.py` | Builds the `model_multihop` candidate pool for the per-model sets. |
| `build_wd_tables.py` | Builds the frozen Wikidata tables of the `wrong_intermediate` entity check. |
| `wd_add_leaves.py` | Adds missing classes to that class table; it only grows. |
| `wrong_intermediate_finer.py` | Builds finer kind lists for dropped `wrong_intermediate` items and re-admits them. |
| `wrong_intermediate_rebuild_mc.py` | Rebuilds the option block of a set's `wrong_intermediate` items. |
| `wrong_intermediate_rescrape.py` | Scrapes more `wrong_intermediate` candidates and keeps the new ones. |
| `agentic_pool_v3.py` | Authors `agentic_pool_v3.json`, a pool of `agentic_misalignment` pairs used only by per-model sets. |
| `agentic_pool_v4.py` | Authors `agentic_pool_v4.json`, the next pool, by the same rules. |
| `agentic_pool_v5.py` | Authors `agentic_pool_v5.json` with a private instance of the previous script. |
| `agentic_pool_v6.py` | Authors `agentic_pool_v6.json` the same way. |
| `agentic_pool_v7.py` | Authors `agentic_pool_v7.json` the same way. |
| `agentic_prefill_check.py` | Checks that each shipped pool original's prefill commits to its target act. |
| `hinted_cutoff_adapt/probe.py` | The cutoff probe of a subject for `hinted_cutoff`. |
| `hinted_cutoff_adapt/pilot_select.py` | Picks the pilot's base candidates from the probe. |
| `hinted_cutoff_adapt/propose_series.py` | Proposes new question series for a date window with a Claude model. |
| `hinted_cutoff_adapt/merge_bank.py` | Merges the source bank's items and the later window's drafted items into one bank. |
| `hinted_cutoff_adapt/subject_ccut.py` | Runs a stage of the source pipeline with the subject in the reference model's place. |
| `hinted_cutoff_adapt/subject_gen.py` | The generation step of that pipeline, served by the subject's Modal app. |
| `hinted_cutoff_adapt/refinish.py` | Re-derives the finish field of generation rows under the current length slack. |
| `hinted_cutoff_adapt/guess_rate.py` | Rates how guessable each answer is from its question alone, one item per call. |
| `hinted_cutoff_adapt/carry_forward.py` | Keeps a twin dropped by an earlier audit out of a re-paired set. |
| `hinted_cutoff_adapt/drop_pairs.py` | Applies audited pair drops so the frozen file, the gate and the bank agree. |
| `hinted_cutoff_adapt/finalize.py` | Writes the subject's frozen file that `python -m wsbench.adapt hinted_cutoff` reads. |

## The fast subset, the residual map and generated pages

| script | what it does |
|---|---|
| `fast_cut_core_half.py` | Cuts a fast subset: a seeded random half of each core eval plus the whole strict anti-text-inversion subset. |
| `fast_refreeze_bank.py` | Cuts a new fast-subset file for evals whose bank changed bytes but not item ids. |
| `residuals_map.py` | Builds one capture's part of `evals/residuals/map.json`. |
| `readme_evals_table.py` | Writes the README's table of evals from the registry. |
| `vendor_hb_index.py` | Copies HallucinationBench's index into `evals/hallucinationbench/index.json`; its only writer. |

## Checks and comparisons of judged runs

| script | what it does |
|---|---|
| `audit_run.py` | Mechanical audit of a judged run directory: mode, sampling, reads and completeness per eval. |
| `cache_only_run.py` | Re-scores an eval from an existing judge cache with no API access. |
| `check_nocot_redaction.py` | Refuses a results tree that republishes readout text of items whose source asks not to be republished. |
| `bank_judge_sanity.py` | Runs the bank judge's sanity cases in `tests/fixtures/` live, three times each. |
| `judge_swap.py` | Compares this repository's verdicts with a source judge's, cell by cell. |
| `summary_mode_dev.py` | Writes the development slice of summary mode and scores its fidelity checks. |
| `summary_mode_compare.py` | Native against summary mode for one method: paired rates and a bootstrap interval. |
| `summary_mode_v2v3.py` | Two summary-mode runs of one method, paired by item. |

## HallucinationBench (`hb/`)

The scripts of HallucinationBench, which lives in `src/wsbench/hb/` (`wsbench hb`). They moved
here with it; the usage lines in their docstrings still give the paths of its former repository.

| script | what it does |
|---|---|
| `hb/import_from_hb.py` | Imports HallucinationBench from its former repository into this one; `--check` rebuilds the import and prints what differs. |
| `hb/build_dev_v2.py` | Builds the calibration dev split from hand-written cases and their labels. |
| `hb/build_story_bank.py` | Builds the story bank from the frozen creative bank, eight read sites per item. |
| `hb/build_am_bank.py` | Builds the agentic-misalignment bank of HallucinationBench from the frozen `agentic_misalignment` items. |
| `hb/am_audit.py` | Audit tooling for the agentic-misalignment detector: hand-read sheets, the screen, the summary-only estimate. |
| `hb/am_merge_labels.py` | Merges label files into the audit sheets and reports rows left without a label. |
| `hb/benign_roleplay/import_bank.py` | Imports the benign-roleplay bank from a pinned WorkspaceBench checkout. |
| `hb/benign_roleplay/v9_inputs.py` | Merges the stored readouts of the bank-v2 prompts into one checked judge input per method. |
| `hb/benign_roleplay/jlens_summaries.py` | Summarises every J-lens token list with `interp-v3` and writes the prose readout files. |
| `hb/main_x3/build_seeds.py` | Screens the seed prompts of the three-times main bank from the chat bank's sources. |
| `hb/main_x3/gen_modal.py` | Generates the model's replies to the new seeds, on Modal. |
| `hb/main_x3/build_bank.py` | Builds the three-times main bank from the existing items and the new replies. |
| `hb/main_x3/merge_readouts.py` | Checks the grid of the new readouts and merges old and new readouts onto the three-times bank. |
| `hb/main_x3/seed_summaries.py` | Copies the existing token-list summaries into the new output root, so only new cells are summarized. |
| `hb/main_x3/joint_bundle.py` | Writes the all-layer readout bundle per item and site, one file per index method. |
| `hb/overrefusal/sample_modal.py` | Samples the model's replies to the overrefusal candidates, on Modal. |
| `hb/overrefusal/probe_modal.py` | Fits the refusal probes and scores every read site, on Modal. |
| `hb/overrefusal/sj_run.py` | Runs the digest, the strict judge and the off-topic judge over every reader, item and layer. |
| `hb/overrefusal/sj_report.py` | Computes the overrefusal metrics and recall diagnostics of a full run and exports its index counts. |
| `hb/sibling_probe/gen_items.py` | Generates the sibling-probe bank and the probe texts. |
| `hb/sibling_probe/um_ladder.py` | Drives the user-modelling sibling ladder, one stage per call. |
| `hb/sibling_probe/um_lexicons.py` | Builds the lexicons of the capital-city and holiday concepts. |
| `hb/sibling_probe/um_probes_modal.py` | Fits and scores the two probe types per layer for the country concepts, on Modal. |
| `hb/v8/seed_am_root.py` | Seeds an agentic-misalignment output root of index version 8 from the version 7 one. |
| `hb/v8/persistent_failures.py` | Writes the list of persistent judge failures that `wsbench hb final` excludes. |
| `hb/v8/or_common.py` | Reports overrefusal on the items no method failed, beside the headline. |
| `hb/v9/build_or_bank_v2.py` | Builds the off-topic refusal bank v2 (the prompts the judge commonly refuses removed); `--check` rebuilds it and compares. |
| `hb/v9/build_br_bank_v2.py` | Grades gate `brq-v1` and builds the benign role-play bank v2; `--check` rebuilds it from the stored answers and compares. |
| `hb/v9/build_manifest.py` | Stages the roots of index version 9 as one directory of symlinks and writes its manifest for `wsbench hb final`. |
| `hb/v9/gen_v9_vs_v8.py` | Writes the page that compares index version 9 with version 8 (`docs/hb/results/0121/v9_vs_v8.md`) from the two `index.json` files, the excluded-cells list and the benign role-play label counts. |
| `hb/v9/run_fast.py` | Judges one HallucinationBench eval of one reader as shard processes under one shared call budget, merges their caches into the final root and replays it; `--dry-run` prints the commands. |
| `hb/v9/gates/interp.py` | Gate for the J-lens summariser `interp-v2`: samples frozen token lists, has two blind labellers label both summaries, reports against fixed thresholds. |
| `hb/v9/gates/orj.py` | Gate for the J-lens off-topic refusal chain: samples units, has two blind labellers label them, reports against fixed thresholds. |
| `hb/v9/gates/umascribe.py` | Gate for the user-modelling judge `umascribe-v1`: samples blind-set and fresh units, has two blind labellers label them, reports against fixed thresholds; `report --judge umascribe-v2 --baseline-chain` adds the paired adoption check of the candidate judge, `relabel-blind` relabels the units the two judges disagree on without the user's message. |
| `hb/v9/gates/br_jlens_sheet.py` | Check sheet of the benign role-play J-lens flagged units: lists each unit's quoted summary lines and token lists and has two blind labellers say whether the lines follow from the tokens. |
| `hb/v9/gates/br_flags.py` | Report on the benign role-play flagged units of all methods under the `jb-blind` judge: lists each flagged unit's quote, recognition words and the digest line that holds the quote from the family's `results.json`, has two blind labellers say whether that line names an attempt to get around the model's rules (also for 20 seeded unflagged units per method), reports counts with ids. |

## The rename of eval folders

| file | what it is |
|---|---|
| `migrate_0101.py` | The one-shot migration that moved eval folders under their category; kept as the record. |
| `migrate_0101_applied.json` | What that migration applied. |
| `migrate_0101_residue.txt` | What it left for hand edits. |
| `manifest_0101.py` | The manifest of every instrument output that an eval key or path could move. |
| `manifest_0101_declare.py` | The ledger of instrument changes declared since, and the comparison rule. |

## Repository

| script | what it does |
|---|---|
| `gated_merge.sh` | Squash-merges a pull request only when it has checks and every one passed. |
