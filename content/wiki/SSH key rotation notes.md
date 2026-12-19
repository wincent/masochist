---
tags: wiki ssh
title: SSH key rotation notes
---

I store a detailed copy of these notes (with concrete paths and hostnames etc) on my personal laptop at `~/.ssh/NOTES.md`, but I'm including a somewhat more general version here.

# Policy

- ~~Use [ED25519](https://en.wikipedia.org/wiki/EdDSA) keys (smaller than, faster than, and at least as secure as, RSA keys).~~ Use [ECDSA](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm) NIST P-384 keys (the [new default in OpenSSH as of 2026-12-03](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)) in response to the [December 2026 NSA advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)[^press] alerting of the need to move towards post-quantum cryptography. Note that this is _temporary_; as argued in ["What to Make of the NSA Advisory"](https://words.filippo.io/nsa-advisory/), "RSA and P-384 _might_ be fine as an interim solution, but attacks only get better and quantum computers are still coming, so they can only be a stopgap". Once vendors like GitHub support post-quantum authentication keys (eg. [ML-DSA](https://en.wikipedia.org/wiki/ML-DSA)), I'll have to rotate again.
- Create one(*) key per machine so that they can be independently revoked if compromised (or, for example, if I switch jobs and have to decommission a work machine).
- Use the same key(*) for everything (ie. one key that can push to both GitHub and GitLab etc, rather than different keys for different target hosts).
- Rotate keys every 5 years, synchronizing the rotation date with the one I use for [GPG key rotations](/wiki/GPG_key_rotation_notes), not for security, but for practice (the rotation procedure is complicated enough that I want to prove that I can do it).
- Use filenames(*) of the form `id_ecdsa_$DATE{,.pub}` (eg. `id_ecdsa_20261218.pub` etc).
- Make symlinks at `~/.ssh/id_ecdsa` pointing to the real keys so that `ssh` can find/try it by default without needing to explicitly set up `IdentityFile` in the config.
- Store backups in 1Password.
- Keep the private keys encrypted (duh).

[^press]: See also the press release, ["NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems"](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/).

The (*) in the above is due to the fact that I have to use a [GitHub EMU](https://docs.github.com/en/enterprise-cloud@latest/admin/concepts/identity-and-access-management/enterprise-managed-users) some of the time, and because of the way GitHub does SSH auth (with everybody connecting as `git@github.com`), you can't use the same SSH key for your personal account and your enterprise account. That is, the key is used not only to prove you have access to any given repository, but also to _identify_ you. So, I actually have two SSH keys on my work machine (because I do need to retain access to non-enterprise repositories as well).

# Procedure

1. On work laptop:
   1. Create new keys.
      ```
      ssh-add -l # Make sure old keys are in the agent; in case we need to connect to other hosts.
      cd ~/.ssh
      ssh-keygen -t ecdsa -b 384 -f id_ecdsa_20261218 # Default comment ($USER@$HOST) is fine.
      ssh-keygen -t ecdsa -b 384 -f id_ecdsa_ddoghq_20261218 -C greg.hurrell@ddoghq
      ln -sf id_ecdsa_20261218 id_ecdsa
      ln -sf id_ecdsa_20261218.pub id_ecdsa.pub
      ln -sf id_ecdsa_ddoghq_20261218 id_ecdsa_ddoghq
      ln -sf id_ecdsa_ddoghq_20261218.pub id_ecdsa_ddoghq.pub
      rm id_ed25519*
      ```
   2. Add key files to 1Password, tagged with "ssh", and noting the encryption passphrase[^trick]. The EMU keys go in my work vault; the non-EMU keys go in my personal vault, because they correspond to and allow me to push into repos accessible from my personal (`wincent`) GitHub user.
   3. Mark old key files as archived in 1Password.
2. On personal laptop:
   1. Create new key etc.
      ```
      ssh-add # Make sure old key is in agent; in case we need to connect to other hosts.
      cd ~/.ssh
      ssh-keygen -t ecdsa -b 384 -f id_ecdsa_20261218
      ln -sf id_ecdsa_20261218 id_ecdsa
      ln -sf id_ecdsa_20261218.pub id_ecdsa.pub
      rm id_ed25519*
      ```
   2. Add key files to 1Password, tagged with "ssh", and noting the encryption passphrase.
   3. Mark old key files as archived in 1Password.
   4. ~~SSH to Linux desktop and:~~ (**Note:** I didn't actually do this in my last rotation because I don't currently have a Linux desktop, but I'm keeping this step for posterity):
      1. Add new personal laptop and work laptop public keys to `~/.ssh/authorized_keys`.
      2. Remove old personal laptop and work laptop public keys from `~/.ssh/authorized_keys`.
      3. Create new key etc
         ```
         ssh-add # Make sure old key is in agent; will need it to connect to Linux desktop.
         cd ~/.ssh
         ssh-keygen -t ecdsa -b 384 -f id_ecdsa_20261218
         ln -sf id_ecdsa_20261218 id_ecdsa
         ln -sf id_ecdsa_20261218.pub id_ecdsa.pub
         rm id_ed25519*
         ```
      4. Add key files to 1Password, tagged with "ssh", and noting the encryption passphrase.
      5. Mark old key files as archived in 1Password.
   5. Update the Ansible config that I use to manage my EC2 hosts and the Raspberry Pi on my home network.
      1. Copy public keys into `inventory.yml` under `ssh_public_keys`.
      2. Generate a new "backup" key (see my Ansible repo for how that's actually done).
      2. Deploy:
         ```
         ./run install --tags=authorized_keys,git_backups_ssh
         ```
      3. Manually remove old keys from hosts (Ansible only adds keys, it doesn't remove the old ones).
   6. Import new personal laptop key into AWS console (**NOTE:** As of 2026-12-18 only ssh-rsa and ssh-ed25519 keys are accepted, so I couldn't actually do this rotation):
      1. Go to AWS console → EC2 → Key pairs → Actions → Import key pair; note the name must be unique, so append the date.
      2. Note the key ID
      3. Paste the key ID into my `create-instance` script in my Ansible configs.
      4. Remove the old key.
3. Add new public keys to, and remove old keys from:
   1. GitHub (https://github.com/settings/keys) — all "Authentication", not "Signing" keys; note that the work keys should be authorized for SSO with the GitHub organization.
   2. GitLab (https://gitlab.com/-/user_settings/ssh_keys): same keys as GitHub, again just for "Authentication", no expiry dates.
   3. BitBucket (https://bitbucket.org/account/settings/ssh-keys/): same keys as GitHub.
   4. Codeberg (https://codeberg.org/user/settings/keys): same keys as GitHub, although we don't make use of the backup key here yet; Codeberg also offers the possibility of "verifying" the keys by using them to sign a challenge.
   5. Sourcehut (https://meta.sr.ht/keys): same keys as GitHub, although again we aren't making use of backup key here yet.

[^trick]: To make this easy, it's better to just duplicate the existing item and then edit it (you can replace the associated key file); that way, you don't have to set up the tags again, or worry about adding the key to the wrong vault etc.
