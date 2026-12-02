# Transformers: Devastation wrapper (Winlator Ludashi 5.0 base)

Upload to the ROOT of the public repo (keep paths):
  tfd-patch.zip
  .github/workflows/build-private.yml
  .github/workflows/build.yml, native-x11-test.yml, steam-port.yml  (disabled stubs, overwrite upstream ones)

Secrets (Settings > Secrets and variables > Actions):
  PRIVATE_REPO        e.g. trEEgEcko/tfd-builds   (a PRIVATE repo you create)
  PRIVATE_REPO_TOKEN  PAT with access to that repo
  APK_PASSPHRASE      any strong password (also protects the signing key)

Run: Actions > "Build TFD (hidden output)" > Run workflow.
APK appears in the private repo's Releases (keep the "keystore" release, it is your signing key).

Optional Turnip: add Turnip-710-720-722-v4.5.zip to  app/src/main/assets/tfd/driver/  in the repo.

On the phone: game at  /storage/emulated/0/TRANSFORMERS - Devastation/TransformersDevastation.exe
App id: com.treegecko.tfdevastation (installs next to your normal Winlator).
Menu (top-right dots): Launch game / Share log / Autoboot toggle / Verbose logs.
