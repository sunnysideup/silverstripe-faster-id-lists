## Fixed
- src/FasterIDLists.php: string ID values in the non-numeric `IN(...)` clause are now escaped with `Convert::raw2sql` (SQL injection hardening).

## ⚠️ Upgrade work still to do
- src/FasterIDLists.php: for non-numeric lists, the clause is only built when `include_exclude_option` is true (pre-existing behaviour, not changed).
