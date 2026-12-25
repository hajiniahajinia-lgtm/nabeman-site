# فهرست و طبقه‌بندی فایل‌های مخزن نه به من

این سند یک نمایهٔ راه‌یابی برای فایل‌های شاخهٔ `main` در زمان تهیهٔ فهرست است. دسته‌بندی بر پایهٔ مسیر و نام فایل انجام شده و به‌تنهایی تضمین‌کنندهٔ وضعیت فعال بودن هر قابلیت نیست. برای شناخت رفتار واقعی، کد و آزمون مربوط باید بررسی شود.

## قواعد نگهداری

- فایل‌های ورودی PHP و HTML فعلاً در ریشه می‌مانند؛ جابه‌جایی آن‌ها ممکن است URLها، `include/require`، مسیرهای نسبی و انتشار را مختل کند.
- فایل‌های `migrations/` فقط با پشتیبان دیتابیس و بررسی سازگاری اجرا می‌شوند؛ مرتب‌سازی نام یا ترتیب آن‌ها بدون ممیزی ممنوع است.
- `db.php`، اسرار، نسخه‌های پشتیبان و داده‌های واقعی پایگاه داده وارد مخزن نمی‌شوند و نسخهٔ هاست نباید جایگزین شود.
- تغییرات ساختاری فقط در شاخهٔ جداگانه انجام و پیش از ادغام بازبینی می‌شوند؛ انتشار روی Tetrahost موضوعی جدا و نیازمند تأیید مستقل است.

## نمای کلی پوشه‌ها

| مسیر | کاربرد |
|---|---|
| `.github/workflows/` | آزمون و گردش‌کارهای CI/انتشار |
| `docs/` | مستندات، راهنماها و سوابق فنی |
| `migrations/` | تغییرات نسخه‌بندی‌شدهٔ ساختار پایگاه داده |
| `tests/` | آزمون‌های قراردادی و یکپارچگی |
| ریشهٔ مخزن | صفحات عمومی و نقاط ورود PHP که مسیر فعلی سایت به آن‌ها وابسته است |

## فهرست فایل‌ها بر اساس حوزه

### مستندات و راهنمای پروژه

- `CONTRIBUTING.md`
- `README.md`
- `docs/charter-reviewer-conflict-disclosure-design.md`
- `docs/live-database-preflight-2026-11-10.md`
- `docs/merge-and-production-readiness.md`
- `docs/migration-recovery-runbook.md`
- `docs/migration-safety-audit-2026-11-09.md`
- `docs/participation-concept-map.md`
- `docs/repository-structure.md`
- `docs/tetrahost-deployment.md`

### گردش‌کارها و تنظیمات مخزن

- `.cpanel.yml`
- `.editorconfig`
- `.gitattributes`
- `.github/workflows/deploy-login-only.yml`
- `.github/workflows/deploy-tetrahost.yml`
- `.github/workflows/php-lint.yml`
- `.github/workflows/test-ssh-tetrahost.yml`
- `.gitignore`

### مهاجرت‌ها و ساختار پایگاه داده

- `community_duties.sql`
- `community_hierarchy.sql`
- `community_member_removal.sql`
- `community_parent_votes.sql`
- `migration_execution_candidates.sql`
- `migration_execution_election_urgency.sql`
- `migrations/.htaccess`
- `migrations/20261022_create_topic_voting_urgency_votes.sql`
- `migrations/20261024_community_member_removal.sql`
- `migrations/20261027_community_finance_assets.sql`
- `migrations/20261027_topic_execution_monitoring.sql`
- `migrations/20261028_community_donations.sql`
- `migrations/20261028_create_topic_discussions.sql`
- `migrations/20261028_execution_election_schema.sql`
- `migrations/20261029_create_community_idea_feedback.sql`
- `migrations/20261029_create_community_idea_revisions.sql`
- `migrations/20261029_execution_stages.sql`
- `migrations/20261030_expertise_weighting_core.sql`
- `migrations/20261031_expertise_vote_weights.sql`
- `migrations/20261031_topic_expertise_proposal_voting.sql`
- `migrations/20261031_topic_expertise_proposals.sql`
- `migrations/20261101_expertise_domain_voting.sql`
- `migrations/20261101_preserve_historical_vote_weights.sql`
- `migrations/20261102_expertise_application_workflow.sql`
- `migrations/20261103_expertise_independent_reviews.sql`
- `migrations/20261104_community_budget_request_links_indexes.sql`
- `migrations/20261104_expertise_not_approved_status.sql`
- `migrations/20261105_expertise_open_deadline_alignment.sql`
- `migrations/20261105_login_rate_limits.sql`
- `migrations/20261105_topic_categories.sql`
- `migrations/20261105_topic_categories_community_scope.sql`
- `migrations/20261106_collective_knowledge_library.sql`
- `migrations/20261106_community_law_objections_schema_repair.sql`
- `migrations/20261106_knowledge_publication_community_vote.sql`
- `migrations/20261107_community_charter_amendments.sql`
- `migrations/20261107_community_charter_foundation.sql`
- `migrations/20261107_community_law_authority_review.sql`
- `migrations/20261107_community_law_direct_voting.sql`
- `migrations/20261107_community_law_final_results.sql`
- `migrations/20261107_community_law_final_review_appeals.sql`
- `migrations/20261107_community_law_framework.sql`
- `migrations/20261107_community_law_legal_screening.sql`
- `migrations/20261107_community_law_position_discussions.sql`
- `migrations/20261107_community_law_voting_rule_approval.sql`
- `migrations/20261107_community_law_voting_rules.sql`
- `migrations/20261107_community_parent_vote_rounds.sql`
- `migrations/20261107_expertise_competency_history.sql`
- `migrations/20261107_topic_expertise_profiles.sql`
- `migrations/20261107_topic_expertise_voter_weight_snapshots.sql`
- `migrations/20261108_community_charter_amendment_appeal_assignments.sql`
- `migrations/20261108_community_decision_knowledge_link.sql`
- `migrations/20261108_community_decision_ledger.sql`
- `migrations/20261108_community_decision_ledger_backfill.sql`
- `migrations/20261108_community_law_change_control.sql`
- `migrations/20261108_community_law_change_effects.sql`
- `migrations/20261108_community_law_change_review.sql`
- `migrations/20261108_community_law_change_voting.sql`
- `migrations/20261108_community_law_conformity_workflow.sql`
- `migrations/20261108_community_law_decision_origin.sql`
- `migrations/20261108_community_law_outcome_corrective_actions.sql`
- `migrations/20261108_community_law_outcome_followups.sql`
- `migrations/20261108_community_law_outcome_reassessments.sql`
- `migrations/20261108_community_law_outcome_reports.sql`
- `migrations/20261108_community_law_outcome_reviews.sql`
- `migrations/20261108_community_law_z1_amendment_00_workflow.sql`
- `migrations/20261108_community_law_z1_amendment_10_submission.sql`
- `migrations/20261108_community_law_z1_amendment_20_voting.sql`
- `migrations/20261108_community_law_z1_amendment_30_parent_review.sql`
- `migrations/20261108_community_law_z2_scope_notices.sql`
- `migrations/20261108_community_law_z3_version_notices.sql`
- `migrations/20261109_community_hierarchy_change_history.sql`
- `migrations/20261109_community_law_amendment_parent_review_rounds.sql`
- `migrations/20261109_community_law_conformity_review_rounds.sql`
- `migrations/20261109_community_law_corrective_completion_retries.sql`
- `migrations/20261109_community_law_corrective_completion_reviews.sql`
- `migrations/20261109_topic_intent_classification.sql`
- `migrations/20261109_z_community_decision_topic_intent.sql`
- `migrations/20261110_community_charter_initial_adoption.sql`
- `migrations/20261111_community_charter_reviewer_conflicts.sql`
- `migrations/20261112_parent_law_enactment_conformity.sql`
- `migrations/20261202_about_questions.sql`
- `migrations/recovery_guard.php`

### آزمون‌ها

- `tests/community_charter_amendments_integration_test.php`
- `tests/community_charter_amendments_test.php`
- `tests/community_decision_knowledge_link_integration_test.php`
- `tests/community_decision_knowledge_separation_integration_test.php`
- `tests/community_decision_ledger_backfill_integration_test.php`
- `tests/community_decision_ledger_integration_test.php`
- `tests/community_hierarchy_history_access_contract_test.php`
- `tests/community_law_amendment_membership_lock_contract_test.php`
- `tests/community_law_amendment_notice_contract_test.php`
- `tests/community_law_amendment_vote_contract_test.php`
- `tests/community_law_appeal_completion_contract_test.php`
- `tests/community_law_appeal_ui_contract_test.php`
- `tests/community_law_change_control_integration_test.php`
- `tests/community_law_change_voter_eligibility_contract_test.php`
- `tests/community_law_conformity_case_access_contract_test.php`
- `tests/community_law_conformity_membership_lock_contract_test.php`
- `tests/community_law_conformity_transaction_contract_test.php`
- `tests/community_law_corrective_completion_ui_contract_test.php`
- `tests/community_law_decision_origin_migration_test.php`
- `tests/community_law_hierarchy_helpers_test.php`
- `tests/community_law_implementation_integration_test.php`
- `tests/community_law_lifecycle_contract_test.php`
- `tests/community_law_multi_appeal_contract_test.php`
- `tests/community_law_origin_integration_test.php`
- `tests/community_law_outcome_reports_integration_test.php`
- `tests/community_law_parent_child_access_contract_test.php`
- `tests/community_law_parent_descendant_scope_contract_test.php`
- `tests/community_law_parent_enactment_conformity_contract_test.php`
- `tests/community_law_parent_enactment_notice_contract_test.php`
- `tests/community_law_scope_contract_test.php`
- `tests/community_law_ui_labels_contract_test.php`
- `tests/community_law_voting_rule_threshold_contract_test.php`
- `tests/community_parent_change_conformity_contract_test.php`
- `tests/deploy_workflow_migration_upload_test.php`
- `tests/manual/test-nabeman.html`
- `tests/migration_order_test.php`
- `tests/migration_recovery_guard_integration_test.php`
- `tests/migration_runner_plan_mode_contract_test.php`
- `tests/topic_intent_classification_contract_test.php`
- `tests/topic_intent_classification_integration_test.php`

### جامعه‌ها، عضویت و ساختار اجتماعی

- `add_community.php`
- `community.php`
- `community_charter_amendment_action.php`
- `community_charter_amendments.php`
- `community_charter_conflict_helpers.php`
- `community_decision_ledger.php`
- `community_duty_action.php`
- `community_hierarchy_history.php`
- `community_law_amendment_helpers.php`
- `community_law_amendments.php`
- `community_law_change_action.php`
- `community_law_change_cases.php`
- `community_law_change_helpers.php`
- `community_law_conformity_action.php`
- `community_law_conformity_cases.php`
- `community_law_conformity_helpers.php`
- `community_law_helpers.php`
- `community_law_outcome_action.php`
- `community_laws.php`
- `community_member_removal_helpers.php`
- `community_reports.php`
- `community_stats.php`
- `create_community.php`
- `create_community_page.php`
- `enter_community.php`
- `guest_communities.php`
- `guest_community.php`
- `join_community.php`
- `leave_community.php`
- `set_community_parent.php`

### موضوع‌ها، ایده‌ها و گفت‌وگو

- `add_idea.php`
- `add_idea_feedback.php`
- `add_topic.php`
- `add_topic_category.php`
- `add_topic_discussion.php`
- `archived_topics.php`
- `edit_idea.php`
- `increase _rationality.php`
- `increase_priority.php`
- `increase_reasonablity.php`
- `increase_urgency.php`
- `process_expired_topics.php`
- `toggle_priority.php`
- `topic_expertise_profile.php`
- `topic_expertise_profile_action.php`
- `topic_expertise_proposal_submit.php`
- `topic_expertise_proposal_vote.php`
- `update_idea.php`
- `update_idea_ajax.php`
- `update_idea_feedback_status.php`
- `update_topic.php`
- `update_topic_ajax.php`
- `update_urgency._votes.php`
- `update_urgency.php`

### منشور، قوانین و سازوکار حکمرانی

- `governance.html`
- `request_member_removal.php`
- `vote_member_removal.php`

### تخصص و ارزیابی تخصصی

- `expertise.php`
- `expertise_action.php`
- `expertise_domain_action.php`
- `give_score.php`

### اجرا، نظارت و امور مالی

- `donations.php`
- `execution.php`
- `finance.php`
- `finance_helpers.php`
- `stats.php`
- `submit_popularity.php`
- `submit_social.php`

### صفحات عمومی، معرفی و جست‌وجو

- `about.html`
- `index.html`
- `introduction.html`
- `login.php`
- `logout.php`
- `register.php`
- `robots.txt`
- `search.php`
- `sitemap.php`
- `visitor-questions.html`

### پروفایل و ابزارهای کاربر

- `get_user.php`
- `get_user_info.php`
- `profile.php`
- `votes.php`

### سایر فایل‌ها و منابع

- `about_questions_api.php`
- `collective_knowledge_finalizer.php`
- `knowledge_library.php`

---

**آمار این فهرست:** 224 فایل متنی/کدی در درخت بازگشتی شاخهٔ مبنا؛ پوشه‌ها جدا از شمارش فایل‌ها هستند. این فهرست جایگزین بررسی وابستگی‌ها و مسیرهای اجرایی نیست.


## موارد نیازمند ممیزی پیش از هرگونه جابه‌جایی یا تغییر نام

در مرور اولیه، سه نام فایل از نظر فاصله‌گذاری یا املای نام‌گذاری غیرعادی‌اند. فایل‌ها در شاخهٔ فعلی وجود دارند و فعلاً عمداً تغییر نام داده نشده‌اند:

| نام فعلی | نکته | اقدام امن بعدی |
|---|---|---|
| `increase _rationality.php` | فاصلهٔ ناخواسته پیش از زیرخط در نام فایل | یافتن همهٔ ارجاع‌های مستقیم و مسیرهای فراخوانی؛ سپس تصمیم دربارهٔ حفظ یا اصلاح نام |
| `update_urgency._votes.php` | نقطهٔ غیرمعمول میان `urgency` و `_votes` | بررسی فرم‌ها، actionها و پیوندهای مستقیم پیش از هر تغییر |
| `increase_reasonablity.php` | املای نام فایل احتمالاً نادرست است (`reasonablity`) | بررسی ارجاع‌ها و سازگاری URL؛ تغییر نام فقط همراه با اصلاح تمام ارجاع‌ها |

**قاعده:** وجود نام غیرمعمول دلیل کافی برای تغییر نام نیست. تا وقتی همهٔ ارجاع‌های PHP/HTML/JavaScript، فرم‌ها، پیوندها و گردش‌کارهای انتشار بررسی نشده‌اند، نام و محل فایل حفظ می‌شود.


## گزارش وابستگی‌ها

- `docs/dependency-audit.md` — دامنه ممیزی اولیه، صفحات نمونه‌برداری‌شده، وابستگی‌های مفهومی و اقدامات لازم پیش از هر تغییر ساختاری.
