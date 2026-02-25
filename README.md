# YubiKey GPG Setup for Commit Signing

## Purpose

This guide walks through setting up ed25519 GPG keys on a YubiKey for signing Git commits. It is intended for someone starting with a new or freshly reset YubiKey on macOS.

By the end of this guide you will have:

- A master key (Certify only) backed up offline
- Sign, Encrypt, and Authentication subkeys stored on the YubiKey
- One or more UIDs (identities/emails) attached to the key
- Git configured to sign commits using the YubiKey

## Overview

The setup follows a security-first approach. A master key is generated with Certify-only capability. Three subkeys are created for signing, encryption, and authentication. All subkeys are moved to the YubiKey, and the master key is removed from the machine and stored in a secure offline backup.

The YubiKey holds only the private subkeys. It has no knowledge of UIDs, expiry, or trust — all of that lives in the public key on your machine. The master key backup allows you to revoke subkeys, generate new ones, add UIDs, or extend expiry in the future without losing your identity.

```
Master Key (Certify only) -- backed up offline
  |-- Sign Subkey          -- on YubiKey (slot 1)
  |-- Encrypt Subkey       -- on YubiKey (slot 2)
  |-- Auth Subkey          -- on YubiKey (slot 3)
```

## Prerequisites

```bash
brew install gnupg ykman pinentry-mac
```

## 1. Verify YubiKey Is Detected

Plug in the YubiKey and run:

```bash
ykman info
gpg --card-status
```

`gpg --card-status` should display the YubiKey details. The `General key info` field will show `[none]` if no keys are loaded yet. This is expected.

## 2. Generate Master Key (Certify Only)

Have your passphrase ready before starting. The generation process will time out if you take too long to enter it. A memorable phrase of 4-5 random words works well. Decide on it now before running the command.

```bash
gpg --expert --full-generate-key
```

When prompted:

1. Key type: select `11` (set your own capabilities)
2. The default enabled actions are Sign and Certify. Press `S` to disable Sign, leaving only Certify.
3. Press `Q` to confirm.
4. Elliptic curve: select `ed25519`
5. Expiry: choose a duration (e.g. `2y` for 2 years, `10y` for 10 years, or `0` for no expiry). Expiry can be extended later with the master key.
6. Real name: your name
7. Email: your primary email
8. Comment: leave blank
9. Passphrase: set a strong passphrase. A memorable phrase of 4-5 random words works well.

Note the key ID from the output. It is used in all subsequent steps.

## 3. Add Subkeys

```bash
gpg --expert --edit-key YOUR_KEY_ID
```

### 3a. Sign Subkey

```
gpg> addkey
```

- Type: `11` (set your own capabilities)
- Toggle until only Sign is enabled, then press `Q`
- Curve: ed25519
- Expiry: match the master key

### 3b. Encrypt Subkey

```
gpg> addkey
```

- Type: `12` (ECC encrypt only)
- Curve: cv25519
- Expiry: match the master key

### 3c. Auth Subkey

```
gpg> addkey
```

- Type: `11` (set your own capabilities)
- Toggle until only Authenticate is enabled, then press `Q`
- Curve: ed25519
- Expiry: match the master key

Save and exit:

```
gpg> save
```

## 4. Add UIDs

A UID is a name and email identity attached to the key. You can add multiple UIDs — for example a personal email and a corporate email. Each email used for Git commits must be present as a UID on the key.

Add all UIDs before backing up, so the backup includes everything.

```bash
gpg --expert --edit-key YOUR_KEY_ID
```

```
gpg> adduid
```

Enter the name, email, and leave comment blank. Repeat `adduid` for each additional identity.

Save and exit:

```
gpg> save
```

## 5. Set Primary UID

The primary UID is the default identity shown in key listings and tools. The most recently added UID appears at the top of the list by default.

To change the primary:

```bash
gpg --expert --edit-key YOUR_KEY_ID
```

List the UIDs — they are numbered starting from 1. Select the one you want as primary:

```
gpg> uid N
gpg> primary
gpg> save
```

Replace `N` with the number of the UID you want as primary.

## 6. Trust the Key

```bash
gpg --edit-key YOUR_KEY_ID
```

```
gpg> trust
```

Select `5` (ultimate trust) and confirm.

```
gpg> quit
```

All UIDs should now show `[ultimate]`.

## 7. Back Up Keys

This must be done before moving subkeys to the YubiKey. The move is destructive — it removes the private subkeys from your machine.

```bash
gpg --export-secret-keys --armor YOUR_KEY_ID > master-key-backup.asc
gpg --export --armor YOUR_KEY_ID > public-key.asc
```

Verify the backup contains the master key and all three subkeys:

```bash
gpg --show-keys master-key-backup.asc
```

You should see `sec`, `uid` entries for each identity, and three `ssb` entries.

Store `master-key-backup.asc` in a secure offline location such as an encrypted USB drive or a password manager. This file is required for key recovery, renewal, adding UIDs later, or setting up a backup YubiKey.

If you anticipate loading the same subkeys onto a second YubiKey in the future, confirm that the backup includes subkeys before proceeding. Once the subkeys are moved to the YubiKey, the local copies are deleted and cannot be recovered.

## 8. Move Subkeys to YubiKey

Ensure the YubiKey is plugged in.

```bash
gpg --edit-key YOUR_KEY_ID
```

### Move Sign subkey

```
gpg> key 1
```

An asterisk appears next to the selected subkey.

```
gpg> keytocard
```

Select slot `1` (Signature key). Enter your passphrase and admin PIN when prompted. The default admin PIN after a reset is `12345678`.

Deselect:

```
gpg> key 1
```

### Move Encrypt subkey

```
gpg> key 2
gpg> keytocard
```

Select slot `2` (Encryption key).

```
gpg> key 2
```

### Move Auth subkey

```
gpg> key 3
gpg> keytocard
```

Select slot `3` (Authentication key).

Save:

```
gpg> save
```

## 9. Remove Master Key from Machine

The master key should not remain on your everyday machine. Remove it and re-import only the public key:

```bash
gpg --delete-secret-keys YOUR_KEY_ID
gpg --import public-key.asc
gpg --card-status
```

Verify:

```bash
gpg --list-secret-keys --keyid-format long
```

You should see:

- `sec#` for the master key — the `#` indicates the private key is not present on this machine
- `ssb>` for each subkey — the `>` indicates the private key is on the YubiKey

## 10. Configure Pinentry (macOS)

Pinentry allows GPG to prompt for the YubiKey PIN through a native dialog.

```bash
echo "pinentry-program $(which pinentry-mac)" >> ~/.gnupg/gpg-agent.conf
gpgconf --kill gpg-agent
```

## 11. Change YubiKey PINs

The default PINs after a reset are `123456` (User PIN) and `12345678` (Admin PIN). Change both.

PINs are just strings — they can be numbers, words, or a mix. The only rules are minimum length (6 for User PIN, 8 for Admin PIN) and maximum length (127 characters). There are no uniqueness or special character requirements.

```bash
gpg --edit-card
```

```
gpg/card> admin
gpg/card> passwd
```

- Option `1`: Change User PIN
- Option `3`: Change Admin PIN

```
gpg/card> quit
```

## 12. Configure Git

Find the Sign subkey ID (the subkey marked with `[S]`):

```bash
gpg --list-keys --keyid-format long
```

Configure Git to use it:

```bash
git config --global user.signingkey YOUR_SIGN_SUBKEY_ID
git config --global commit.gpgsign true
git config --global gpg.program $(which gpg)
```

To have commits show as verified on GitHub or other hosting platforms, upload the contents of `public-key.asc` as a GPG key in your account settings. Each email in the GPG key must also be added and verified in the hosting platform's email settings.

## 13. Test

```bash
mkdir /tmp/test-sign && cd /tmp/test-sign && git init
git commit --allow-empty -m "test signed commit"
git log --show-signature
```

The YubiKey should blink and prompt for your User PIN. The log output should show a valid GPG signature.

## 14. Git Configuration with Multiple UIDs

When multiple UIDs are configured on the key, Git uses the `user.email` config to determine which email goes on each commit. The email must match one of the UIDs on the GPG key, otherwise the hosting platform will not show it as verified.

If different emails are used for different contexts, such as a personal email for open source and a corporate email for work, there are two approaches.

### Per-repo email override

The global config keeps the primary email. Specific repos override it as needed:

```bash
cd ~/work/some-repo
git config user.email "you@company.com"
```

### Directory-based config

In `~/.gitconfig`, use conditional includes to apply different emails based on the repo location:

```
[user]
    name = Your Name
    email = you@personal.com
    signingkey = YOUR_SIGN_SUBKEY_ID

[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

In `~/.gitconfig-work`:

```
[user]
    email = you@company.com
```

Everything under `~/work/` automatically uses the corporate email. The signing key stays the same in both cases — both emails are UIDs on the same key, so the same subkey signs for both.
