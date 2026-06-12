# GordanBacktest Backup 20260612T020744Z

This branch stores a snapshot archive of `/workspace/GordanBacktest`.

Files:
- `GordanBacktest-20260612T020744Z.tar.gz.part-00`
- `GordanBacktest-20260612T020744Z.tar.gz.part-01`
- `GordanBacktest-20260612T020744Z.tar.gz.part-02`
- `GordanBacktest-20260612T020744Z.tar.gz.sha256`

Restore:
```bash
cat GordanBacktest-20260612T020744Z.tar.gz.part-* > GordanBacktest-20260612T020744Z.tar.gz
sha256sum -c GordanBacktest-20260612T020744Z.tar.gz.sha256
tar -xzf GordanBacktest-20260612T020744Z.tar.gz
```
