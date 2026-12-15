# Principles

Reusable technical claims, each one a thing I would want true in any of my work (if applicable).
Start here if you are setting up a project and want the settled answers.

Listed roughly in the order they build on each other rather than alphabetically, starting from the
most general.

- [Treat warnings as errors](treat_warnings_as_errors.md) - the most general of these: keep the warning count at zero so a new one is visible
- [Guard invariants at commit-time, not review-time](guard_invariants_at_commit_time_not_review_time.md) - the case for spending automation instead of reviewer attention
- [Mirror every local guard in CI](mirror_every_local_guard_in_ci.md) - why the commit hook alone is not the boundary
- [Autofix in the hook, don't just flag](autofix_in_the_hook_dont_just_flag.md) - when a hook should edit the file rather than complain about it
- [Order auto-fixers so later ones do not re-dirty earlier output](order_auto_fixers_so_later_ones_do_not_re_dirty_earlier_output.md) - what goes wrong once you have more than one fixer
- [Verify a pre-commit hook's file-type filter actually matches your file](verify_a_pre_commit_hooks_file_type_filter_actually_matches_your_file.md) - how a hook can pass without ever having looked at your file
- [A markdown autofixer can corrupt YAML frontmatter it treats as content](a_markdown_autofixer_can_corrupt_yaml_frontmatter_it_treats_as_content.md) - the specific way an autofixer eats a frontmatter block
- [Pin pre-commit hooks to frozen revisions](pin_pre_commit_hooks_to_frozen_revisions.md) - hooks run arbitrary code on your tree, so pin them like dependencies
- [Pin GitHub Actions to full commit SHAs](pin_github_actions_to_full_commit_shas.md) - the same argument for CI, where a tag is a mutable pointer at your secrets
- [Pin transitive runtime dependencies, not just the tool](pin_transitive_runtime_dependencies_not_just_the_tool.md) - pinning the tool is not enough when the tool launches a browser
- [Install from a frozen lockfile in CI](install_from_a_frozen_lockfile_in_ci.md) - making CI fail on a stale lockfile instead of quietly resolving around it
- [Batch dependency updates with a cooldown, not a firehose](batch_dependency_updates_with_a_cooldown_not_a_firehose.md) - how to keep an update bot from becoming noise you learn to ignore
- [Keep transitive dependencies in the regular update cycle](keep_transitive_dependencies_in_the_update_cycle.md) - the packages nobody chose, which is why nobody is watching them
- [Keep declared toolchain versions in sync, and guard it](keep_declared_toolchain_versions_in_sync_and_guard_it.md) - what to do when the same fact has to live in two files
- [A version stamp is bookkeeping about capabilities, not a lock](a_version_stamp_is_bookkeeping_about_capabilities_not_a_lock.md) - how a tool copied into place asks something of state it does not own
- [Validate config files against their published schema](validate_config_files_against_their_published_schema.md) - linting the configuration, not just the content
- [Document a rationale for every disabled lint rule](document_a_rationale_for_every_disabled_lint_rule.md) - why a bare suppression is indistinguishable from an accident
- [Grant least-privilege CI permissions at both workflow and job level](grant_least_privilege_ci_permissions_at_both_workflow_and_job_level.md) - scoping a CI token twice, so a job holds only what it uses
- [A secret's security is its weakest live copy, not its strongest store](a_secrets_security_is_its_weakest_live_copy.md) - moving a secret to a safer store does not delete the plaintext copy it came from
- [Split CI jobs for attributable failure and minimal dependencies](split_ci_jobs_for_attributable_failure_and_minimal_dependencies.md) - cutting a workflow where you want the red check to point
- [Name every CI step so the run log reads as a narrative](name_every_ci_step_so_the_run_log_reads_as_a_narrative.md) - making a failing run readable before you expand anything
- [Bound every CI job with an explicit timeout](bound_every_ci_job_with_an_explicit_timeout.md) - the six-hour default, and why it is never what you meant
- [Cancel superseded CI runs with a concurrency group](cancel_superseded_ci_runs_with_a_concurrency_group.md) - not spending a runner on a commit nobody is waiting for any more
- [Run CI steps under a strict shell (errexit, pipefail)](run_ci_steps_under_a_strict_shell_errexit_pipefail.md) - the failure a lenient shell swallows in the middle of a pipe
- [A test that cannot run must fail loudly, never skip into a green result](a_test_that_cannot_run_must_fail_loudly_never_skip_into_a_green_result.md) - the difference between a check that passed and a check that never ran
- [A sandbox test must use the live working-tree source and rebuild fresh each run](a_sandbox_test_must_use_the_live_working_tree_source_and_rebuild_fresh_each_run.md) - how a sandbox test starts testing a stale copy of itself
- [End-to-end test an LLM skill by driving a real agent in a disposable fake HOME](end_to_end_test_an_llm_skill_by_driving_a_real_agent_in_a_disposable_fake_home.md) - testing a markdown procedure by running an agent against it, not by grepping it
- [A microbenchmark body must not mutate state that outlives one iteration](a_microbenchmark_body_must_not_mutate_state_that_outlives_one_iteration.md) - what the harness measures once it is running your setup's leftovers instead of your input
- [Enforce LF line endings everywhere](enforce_lf_line_endings_everywhere.md) - declaring line endings in more than one place, because one is not believed
- [Declare formatting once, editor-agnostically, via .editorconfig](declare_formatting_once_editor_agnostically_via_editorconfig.md) - the one formatting declaration every editor already reads
- [Keep filenames lowercase with no whitespace](keep_filenames_lowercase_with_no_whitespace.md) - a portability constraint worth a guard, where it applies
- [Make support-tool config files dotfiles](make_support_tool_config_files_dotfiles.md) - keeping the repo root about the project rather than its plumbing
- [Track every committed binary type in .gitattributes](track_every_committed_binary_type_in_gitattributes.md) - not trusting Git to guess which of your files are opaque
- [Enforce a canonical author identity via .mailmap](enforce_a_canonical_author_identity_via_mailmap.md) - one person, one identity in the history, checked mechanically
- [Keep a linear history: block merge, fixup and squash commits](keep_a_linear_history_block_merge_fixup_and_squash_commits.md) - what it takes to actually get the linear history you asked for
- [Give a shared repository two clocks when review is slower than the work](give_a_shared_repository_two_clocks_when_review_is_slower_than_the_work.md) - the second long-lived branch, and the merge back that keeps it honest
- [Make the build interface a self-documenting Makefile](make_the_build_interface_a_self_documenting_makefile.md) - one entry point whose help text cannot drift from its targets
- [Fail early on a missing tool with a message that names it and points at the fix](fail_early_on_a_missing_tool_with_a_message_that_names_it_and_points_at_the_fix.md) - the difference between a guard and a bare command not found
- [Do not make a tool a prerequisite for work it is not needed for](do_not_make_a_tool_a_prerequisite_for_work_it_is_not_needed_for.md) - checking that a listed requirement is on a path anyone walks
- [Resolve a repo's own dev tools through an ephemeral runner, not a project virtualenv](resolve_a_repos_own_dev_tools_through_an_ephemeral_runner_not_a_project_virtualenv.md) - why a git hook must not depend on a virtualenv being active
- [Use PEP 723 inline script metadata for zero-install tooling scripts](use_pep_723_inline_script_metadata_for_zero_install_tooling_scripts.md) - a standalone script that carries its own dependencies
- [A declared-but-inert config documents intent, not enforcement](a_declared_but_inert_config_documents_intent_not_enforcement.md) - keeping a rule that fires on nothing, without believing it protects you
- [Run a type checker against the project environment in CI, not in an isolated hook](run_a_type_checker_against_the_project_environment_in_ci_not_an_isolated_hook.md) - why a checker that cannot see your dependencies passes code it never understood
- [Test a config layering assumption with a marker key](test_a_config_layering_assumption_with_a_marker_key.md) - the one-line experiment that says whether layers merge or replace, before you copy a setting into all of them
- [Enforce the intersection of all renderers and consumers](enforce_the_intersection_of_all_renderers_and_consumers.md) - writing for the least capable tool that will read it
- [Structure docs as the reader's task path - lead with action, defer rationale](structure_docs_as_the_readers_task_path_lead_with_action_defer_rationale.md) - organising a guide around what the reader does next
- [Hand the reader one idea at a time](hand_the_reader_one_idea_at_a_time.md) - why honest, jargon-free prose can still be exhausting to read
- [Name the concrete behaviour, not its abstract label](name_the_concrete_behaviour_not_its_abstract_label.md) - the re-read a category name causes where a behaviour would not
- [Write in a calm, quantified, settled-fact voice - not a promotional one](write_in_a_calm_quantified_settled_fact_voice_not_a_promotional_one.md) - the voice these pages are written in, and its tells on both sides
- [Give every cross-cutting concept one definitional home](give_every_cross_cutting_concept_one_definitional_home.md) - single source of truth, applied to prose instead of code
- [Route a rule to the layer that reaches whoever must obey it](route_a_rule_to_the_layer_that_reaches_whoever_must_obey_it.md) - a page, a hook, a skill or an always-on instruction, chosen by who has to obey
- [Subscribe to shared instruction text rather than pasting a copy](subscribe_to_shared_instruction_text_rather_than_pasting_a_copy.md) - what happens to a block of prose that no later version can reach
- [Give an MCP server an HTTP surface before anything needs one](give_an_mcp_server_an_http_surface_before_anything_needs_one.md) - the consumer that cannot launch a subprocess, and the rewrite it causes if you wait for it
- [A command's progress goes to stderr, its answer to stdout](a_commands_progress_goes_to_stderr_its_answer_to_stdout.md) - the stream question that decides the shape of a slow command's whole output
