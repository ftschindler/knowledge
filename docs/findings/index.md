# Findings

Something I found or learned, or a discovery that cost time once already.
Each records the symptom, what it turned out to be, and how to get past it (if applicable), so the next encounter is short.

A finding is the cheapest page here to write, and deliberately so: it does not have to be
general, it does not have to connect to anything, and it only has to be true and worth not
rediscovering. See
[Give a knowledge base a tier that is not asked to earn its place](../knowledge_management/give_a_knowledge_base_a_tier_that_is_not_asked_to_earn_its_place.md)
for why that tier is the one that fills, and what happens when a finding turns out to carry a
reusable claim.

Here that means four conventions. The title names the **symptom**, in the words you would have
searched for, because that is how anyone arrives. The filename leads with the date it was found,
`20260911_`, and this list runs newest first. A finding about a tool carries `stale_after`, since
its claim is a claim about a version; the reasoning is
[Date a page whose claim is about a version](../knowledge_management/date_a_page_whose_claim_is_about_a_version.md).
And the subject lives in the tags rather than in a directory, per
[Split orthogonal classification axes across folders and tags](../knowledge_management/split_orthogonal_classification_axes_across_folders_and_tags.md).

## 2026

### December

- 2026-12-15: [Freehand cannot use its Responses provider against OVH AI Endpoints](20261215_freehand_cannot_use_its_responses_provider_against_ovh_ai_endpoints.md) - two fields Freehand always sends that OVH refuses, the Chat Completions provider that works instead, and the DeepSeek effort field that fails separately
- 2026-12-10: [The xe driver freezes the whole machine where i915 froze only Plasma](20261210_the_xe_driver_freezes_the_whole_machine_where_i915_froze_only_plasma.md) - a week of render-engine resets, then a lockup with kernel text over the screen and nothing in the journal, and the move back to i915
- 2026-12-10: [A gapless audio CD fails at the first track boundary under cdrecord](20261210_a_gapless_audio_cd_fails_at_the_first_track_boundary_under_cdrecord.md) - a forced SAO burn that dies on a zero-length pregap, a cdrdao that hangs on its progress socket, and the cdrskin pregap setting that works
- 2026-12-06: [mmc0 errors before the LUKS unlock come from the SD reader, not the disk](20261206_mmc0_errors_before_the_luks_unlock_come_from_the_sd_reader_not_the_disk.md) - a PCIe card reader that stops answering on kernel 6.18, register dumps that read all ones, and the blacklist that keeps it out of the boot log
- 2026-12-03: [Plasma on Wayland freezes after an i915 GPU hang, whilst a call carries on](20261203_plasma_on_wayland_freezes_after_an_i915_gpu_hang_whilst_audio_carries_on.md) - a desktop that never recovers from a GPU reset, no TTY because the compositor owns the keyboard, and what to catch before rebooting

### November

- 2026-11-30: [Autologon set up with Autologon.exe is gone after the next boot](20261130_autologon_set_up_with_autologon_exe_is_gone_after_the_next_boot.md) - a logon counter the unattended install left behind, spent before the new account is set up, and a boot that clears the lot without logging a failure
- 2026-11-18: [An MCP server without tool annotations looks destructive to every client](20261118_an_mcp_server_without_tool_annotations_looks_destructive_to_every_client.md) - every hint defaults to the cautious value, so a query tool and a mail-sending one look the same until the server says otherwise
- 2026-11-17: [The Plasma lock screen logs a failed login on every resume, and faillock locks the account](20261117_the_plasma_lock_screen_logs_a_failed_login_on_every_resume.md) - no keypress at all, just a cancelled password prompt that pam_unix calls a wrong password
- 2026-11-10: [docker volume prune -a deletes a Compose database while the stack is down](20261110_docker_volume_prune_a_deletes_a_compose_database_while_the_stack_is_down.md) - volumes named after the directory, a stopped stack that leaves its database unattached, and the worktree that quietly gets an empty one
- 2026-11-10: [Deleting every image and container leaves rootless Docker using 100 GB](20261110_deleting_every_image_and_container_leaves_rootless_docker_using_100g.md) - a build cache and untagged images that no listing shows, stored where most advice does not look

### October

- 2026-10-30: [wshm accepts auto_fix and auto-merge settings that its open-source build never acts on](20261030_wshm_accepts_auto_fix_and_auto_merge_settings_its_open_source_build_never_acts_on.md) - the hook registry that decides an open-core split, and the queue that ranks pull requests and then declines to merge one
- 2026-10-29: [A phantom touch pins the pointer to one point in the system tray](20261029_a_phantom_touch_pins_the_pointer_to_one_point_in_the_system_tray.md) - a touchscreen contact that never lifts, and why an absolute device undoes every attempt to move the mouse away
- 2026-10-20: [uvx --from silently runs the system binary when the package ships no executable](20261020_uvx_from_silently_runs_the_system_binary_when_the_package_ships_no_executable.md) - a download, an install and a plausible version, none of which came from the package
- 2026-10-20: [Bun's auto-install ignores the version pinned in package.json](20261020_bun_auto_install_ignores_the_version_pinned_in_package_json.md) - the clean working directory that costs the pin, and why a skill is better off keeping its node_modules
- 2026-10-15: [A tag pushed after its commit is rejected as missing necessary objects](20261015_a_tag_pushed_after_its_commit_is_rejected_as_missing_necessary_objects.md) - a second push carrying the tag alone, and the release that stopped half way with a version number spent
- 2026-10-14: [A hard freeze leaves no journal, and the last entry is not where it hung](20261014_a_hard_freeze_leaves_no_journal_and_the_last_entry_is_not_where_it_hung.md) - the driver line a frozen boot stops on, which marks where the journal reached disk and nothing else
- 2026-10-14: [ahci probe fails with error -12 on an Intel VMD machine](20261014_ahci_probe_fails_with_error_12_on_an_intel_vmd_machine.md) - a storage controller apparently out of memory, in all 72 boots including the ones that worked
- 2026-10-09: [A ruleset bypass applies to every rule in that ruleset](20261009_a_ruleset_bypass_applies_to_every_rule_in_that_ruleset.md) - why "let me override a red check, but still make me open a pull request" needs two rulesets rather than one setting
- 2026-10-09: [An unpinned puppeteer replaces the Chrome pinned beside it](20261009_an_unpinned_puppeteer_replaces_the_chrome_pinned_beside_it.md) - a version string that read as rigour, next to the implicit one that actually chose the browser
- 2026-10-09: [git-ai uninstall-hooks has no help flag and uninstalls when asked for one](20261009_git_ai_uninstall_hooks_has_no_help_flag_and_uninstalls_when_asked_for_one.md) - the one flag it is safe to try on an unfamiliar command, read as noise and the subcommand run anyway
- 2026-10-01: [A config symlink makes every omo migration fail on start](20261001_a_config_symlink_makes_every_omo_migration_fail_on_start.md) - a path check that follows the link before it judges the name, and a journal that would have overwritten a fortnight of edits had it succeeded
- 2026-10-01: [A plugin upgrade renamed a routing category and breached provider isolation](20261001_a_plugin_upgrade_renamed_a_routing_category_and_breached_provider_isolation.md) - a pin that stayed valid whilst the key it named stopped existing, and the three guards that all declined to notice
- 2026-10-01: [zsh does not expand a tilde in env VAR=~/path, and opencode creates the literal directory](20261001_zsh_does_not_expand_a_tilde_in_env_var_assignments.md) - a shell that leaves the tilde alone, a tool that makes the directory anyway, and an error about neither

### September

- 2026-09-30: [Chromium maximises to the wrong size after an undock, and closing every window does not restart it](20260930_chromium_maximises_to_the_wrong_size_after_an_undock.md) - a window that quietly loses its maximised state, and a PWA that keeps the process alive so the restart never happens
- 2026-09-28: [pymarkdown's fix mode dedents YAML frontmatter](20260928_pymarkdowns_fix_mode_dedents_yaml_frontmatter.md) - an extension that is off by default, and a nested key that loses its indentation into YAML that still parses
- 2026-09-28: [opencode writes its session transcripts into the Claude config directory](20260928_opencode_writes_its_session_transcripts_into_the_claude_config_directory.md) - a directory that fills up where Claude Code has never run, and the session search that stops 50 sessions back
- 2026-09-28: [Git LFS fails when the remote URL has a trailing slash](20260928_git_lfs_fails_when_the_remote_url_has_a_trailing_slash.md) - a character git ignores and the LFS authentication endpoint does not, reported as a permissions error
- 2026-09-28: [Bluetooth A2DP fails with Protocol not available after resume](20260928_bluetooth_a2dp_fails_with_protocol_not_available_after_resume.md) - a session manager that never starts its Bluetooth monitor, because logind's user file and its seat file stopped agreeing
- 2026-09-28: [A Bluetooth headset reconnects in A2DP instead of the saved profile](20260928_a_bluetooth_headset_reconnects_in_a2dp_instead_of_the_saved_profile.md) - a saved profile that is consulted in one of three passes, and the priority that decides the other two
- 2026-09-21: [neo-tree's hide_hidden does not show dotfiles on Linux](20260921_neo_tree_hide_hidden_does_not_show_dotfiles_on_linux.md) - an option that is Windows-only, in the wrong place, and rejected by nothing
- 2026-09-18: [A GitHub token does not authenticate requests to github.com web pages](20260918_a_github_token_does_not_authenticate_github_com_web_pages.md) - a credential the website ignores, and a 404 that cannot be told apart from a deleted repository
- 2026-09-18: [linkspector ignores the httpHeaders in its config](20260918_linkspector_ignores_the_httpheaders_in_its_config.md) - a credential that passes validation, is dropped by both checking passes, and leaves a live link reported as broken
- 2026-09-18: [opencode merges a profile over the base config rather than replacing it](20260918_opencode_merges_a_profile_over_the_base_config_rather_than_replacing_it.md) - the marker key that settled it, and the duplicated setting that argues for the wrong answer
- 2026-09-16: [nanobench reports no Big-O estimate, or one fitted across unrelated runs](20260916_nanobench_reports_no_bigo_estimate_or_one_fitted_across_unrelated_runs.md) - a scaling sweep that collects its data and then throws it away, and a fit that spans benchmarks measuring different things
- 2026-09-11: [Dependabot declines transitive security updates in uv.lock](20260911_dependabot_declines_transitive_security_updates_in_uv_lock.md) - an error naming a version conflict that does not exist, and the two settings that actually caused it

### August

- 2026-08-27: [fs.protected_regular blocks root writes in sticky tmp](20260827_fsprotected_regular_blocks_root_writes_in_sticky_tmp.md) - a root process denied a write to a world-writable file, and the sysctl that explains it
- 2026-08-27: [awiki tracks backlinks via wikilinks only, not Markdown links](20260827_awiki_tracks_backlinks_via_wikilinks_only_not_markdown_links.md) - why an ordinary Markdown link left pages reported as orphans
- 2026-08-27: [awiki title extraction breaks on frontmatter-led source files](20260827_awiki_title_extraction_breaks_on_frontmatter_led_source_files.md) - a tool that titles a page from its first line, meeting a file that opens with YAML
