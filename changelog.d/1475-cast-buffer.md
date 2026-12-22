### Fix: cast bundle exports compile with the updated Workers types (#1475)

The R2 reader now declares the ArrayBuffer it already allocates on both read paths. Exported tar files keep the same format.
