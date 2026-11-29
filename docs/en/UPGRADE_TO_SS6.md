# Upgrading faster-id-lists to Silverstripe CMS 6

## Requirements

### ⚠️ BREAKING CHANGE: Silverstripe 4 and 5 are no longer supported

`composer.json` now requires `silverstripe/framework: ^6.0` (previously `^4.0 || ^5.0`).

- Projects still on SS4/SS5 must stay on the previous release of this module.
- Update your project's constraint for `sunnysideup/faster-id-lists` to the SS6-compatible release when upgrading.
- Ensure your PHP version meets the Silverstripe CMS 6 minimum.

## Security

### SQL escaping in non-numeric ID lists

In `src/FasterIDLists.php`, string ID values in the non-numeric `IN('...')` clause are now escaped with `SilverStripe\Core\Convert::raw2sql`. This hardens the module against SQL injection.

- No code changes are required in your project.
- If you pass IDs that contain quotes or other special characters, the generated SQL now differs. Check any custom code or tests that assert on the raw SQL string.

## Review before release

**🚨 CRITICAL REVIEW REQUIRED: For non-numeric ID lists, the `IN(...)` clause is only built when `include_exclude_option` is true. This behaviour predates the upgrade and was not changed. If you pass a non-numeric list with `include_exclude_option` set to false, no clause is added, so the filter or exclude is silently ignored. Verify this is the intended behaviour in your project.**

**🚨 CRITICAL REVIEW REQUIRED: The only code change in this upgrade is the escaping fix above. The diff contains no other SS6 API adjustments and no test updates. Run your own test suite against SS6, especially for code that uses `DataList` filtering, `Config`/`Configurable`, and raw SQL via `DB`.**

## Housekeeping

- `.agents/` is now git-ignored.
- `docs/en/FINAL_REVIEW.md` was added with the upgrade review notes. It duplicates the points above and can be removed once they are resolved.
