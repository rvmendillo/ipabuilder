# App Store URL → decrypted IPA (GitHub Actions)

This workflow accepts an App Store URL, resolves its numeric App Store ID to a bundle ID, downloads the app with `ipsw` on a macOS runner, and requests offline FairPlay decryption. It is intended for apps you are authorized to access for security research, interoperability, or analysis. Do not use it to bypass paid-app ownership, redistribute apps, or obtain paid features without authorization.

## One-time setup

The FairPlay authorization file **cannot be exported by a hosted GitHub runner**. On your own Apple Silicon Mac, sign in to the Mac App Store with the Apple Account that owns/can access the target app, download at least one iPhone/iPad app with that account, then run:

```sh
ipsw macho export-auth
base64 -i ~/.config/ipsw/fairplay/authorization.fpauth | pbcopy
```

Add the copied value as a GitHub Actions repository secret named `AUTHORIZATION_FPAUTH_BASE64`. Treat it like a password: anyone with it and a matching IPA may be able to decrypt that app's content. Never commit it.

Add these repository secrets for the App Store downloader:
- `APPLE_ID`: Apple Account email.
- `APPLE_PASSWORD`: password used by the ipsw downloader.

**Important:** Apple may require interactive two-factor verification or a fresh sign-in. A standard GitHub-hosted workflow cannot answer an interactive 2FA prompt. If sign-in is challenged, this CI-only sign-in approach will fail; do not disable account security to make it work. The authorization file and downloader sign-in are separate credentials and must correspond to the same Apple Account.

## Run

1. Open **Actions → App Store URL to decrypted IPA → Run workflow**.
2. Paste the complete App Store URL, including `/id123456789`.
3. Wait for the run to finish.
4. Download the `decrypted-ipa` artifact from the run summary.

The workflow currently uses the US-default iTunes lookup endpoint to resolve the URL. Apps unavailable in that storefront may not resolve. The upstream `ipsw download ipa` documentation currently describes direct App Store downloads for free apps; paid apps require valid ownership and may not be downloadable through this workflow.

A decrypted IPA is **not installable as-is**. Decryption does not sign the app or create provisioning profiles. Any later installation requires legitimate signing/provisioning.

## Security and limitations

- Hosted runner is ephemeral; the workflow removes temporary FairPlay files after the job and retains the artifact for one day.
- GitHub Actions secrets are masked, but workflow secrets are still exposed to the job process. Use a dedicated Apple Account where appropriate and review GitHub's security guidance.
- The authorization file must originate from a Mac signed into the same Apple Account that owns the app.
- Hosted macOS runner architecture can vary by runner image; the workflow checks for Apple Silicon and fails clearly if the selected image is Intel.
