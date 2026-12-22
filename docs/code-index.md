# code-index (يُولَّد تلقائياً — لا تقرأه كاملاً)

> الاستعمال: `Grep "اسم_الرمز" docs/code-index.md` ثم Read بنطاق أسطر من الملف الناتج.

<!-- repomap:auto:start (tools/repomap.py — لا تعدّل يدوياً) -->
## Code index (auto)
> 48 ملفاً · 3446 سطراً. للتفاصيل: Grep باسم الرمز ثم Read بنطاق أسطر، لا تقرأ الملفات الكبيرة كاملة.
> الأكبر: RecordsScreen.kt 241 · RegisterScreen.kt 216 · ArchiveScreen.kt 205 · Repository.kt 185 · RegisterViewModel.kt 156 · XlsxWriter.kt 155 · AniraApp.kt 147 · RepositoryTest.kt 146

### ./
- README.md (35)
- build.gradle.kts (10)
- settings.gradle.kts (18)
### .github/workflows/
- android-build.yml (48)
- repomap.yml (41)
- unpack-zip.yml (79)
### app/
- build.gradle.kts (98)
### app/src/main/
- AndroidManifest.xml (42)
### app/src/main/java/ps/anira/aid/
- MainActivity.kt (46): MainActivity
### app/src/main/java/ps/anira/aid/backup/
- BackupBlob.kt (68): BackupRecord, ArchiveMonth, BackupBlob, BeneficiaryRecord.toBackupRecord, BackupRecord.toRawIncoming, BackupBlob.flattenToRaw
- TelegramClient.kt (78): TelegramSendResult, TelegramClient
- TelegramSettingsStore.kt (39): TelegramConfig, TelegramSettingsStore
### app/src/main/java/ps/anira/aid/data/
- AniraDatabase.kt (25): AniraDatabase
- BeneficiaryRecord.kt (51): BeneficiaryRecord
- IdChecksum.kt (21): IdChecksum
- IdGen.kt (18): IdGen
- MonthKey.kt (33): MonthKey
- RecordDao.kt (70): RecordDao
- Repository.kt (185): IngestResult, OverallStats, RawIncomingRecord, Repository
- TextUtils.kt (5): onlyDigits
### app/src/main/java/ps/anira/aid/export/
- PdfWriter.kt (123): PdfWriter
- XlsxWriter.kt (155): XlsxWriter
### app/src/main/java/ps/anira/aid/ui/
- RelationOptions.kt (14): RelationOptions
### app/src/main/java/ps/anira/aid/ui/archive/
- ArchiveScreen.kt (205): ArchiveViewModelFactory, ArchiveScreen
- ArchiveViewModel.kt (59): ArchivedMonth, ImportUiResult, ArchiveViewModel
### app/src/main/java/ps/anira/aid/ui/nav/
- AniraApp.kt (147): AniraApp
### app/src/main/java/ps/anira/aid/ui/records/
- RecordsScreen.kt (241): RecordsViewModelFactory, RecordsScreen
- RecordsViewModel.kt (65): SortMode, RecordsUiState, RecordsViewModel
### app/src/main/java/ps/anira/aid/ui/register/
- RegisterScreen.kt (216): RegisterViewModelFactory, RegisterScreen
- RegisterViewModel.kt (156): IdHintState, RegisterUiState, RegisterViewModel
### app/src/main/java/ps/anira/aid/ui/settings/
- SettingsScreen.kt (122): SettingsViewModelFactory, SettingsScreen
- SettingsViewModel.kt (78): SendStatus, SettingsUiState, SettingsViewModel
### app/src/main/java/ps/anira/aid/ui/theme/
- Color.kt (41): AniraLight, AniraDark
- Theme.kt (50): AniraTheme
- ThemePreferenceStore.kt (29): ThemePreferenceStore
- Type.kt (18)
### app/src/main/res/drawable/
- ic_launcher_background.xml (11)
- ic_launcher_foreground.xml (15)
### app/src/main/res/mipmap-anydpi-v26/
- ic_launcher.xml (6)
- ic_launcher_round.xml (6)
### app/src/main/res/values/
- strings.xml (5)
- themes.xml (13)
### app/src/test/java/ps/anira/aid/data/
- BackupExportTest.kt (94): BackupExportTest
- RepositoryTest.kt (146): RepositoryTest
### app/src/test/java/ps/anira/aid/export/
- XlsxWriterTest.kt (75): XlsxWriterTest
### app/src/test/java/ps/anira/aid/ui/register/
- RegisterViewModelTest.kt (93): RegisterViewModelTest
### tools/
- repomap.py (146): files, symbols, build, main
- ui_audit.py (107): kt_files, audit, top, render, main
<!-- repomap:auto:end -->
