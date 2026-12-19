# Live Boot Utils (for SFSLiveBoot system)

Those scripts help to manage [SFSLiveBoot](https://github.com/SFSLiveBoot)-based linux distribution.

## Common operations

### Quick install (create new system .iso) from scratch

`curl https://raw.githubusercontent.com/SFSLiveBoot/LiveBootUtils/master/quick-build.sh | sh`

### (Re)building SFS component

- rebuild/update existing sfs, retaining settings (environment/git repo etc)
  - `sudo /opt/LiveBootUtils/lbu_cli.py rebuild-sfs `_`/path/to/xx-component.sfs`_
- build a new SFS file from component sources
  - `sudo /opt/LiveBootUtils/lbu_cli.py rebuild-sfs `_`/path/to/xx-component.sfs https://github.com/SFSLive/xx-component-sfs.git env1=val1 env2=val2`_

### Updating SFS components from upstream archive

- Automatically update components which have changed
  - `sudo /opt/LiveBootUtils/lbu_cli.py update-sfs `_`https://mycompany.com/sfs-repo/`_
- Automatically update running system's currently used components (based on their git sources, or `.check-up-to-date` script)
  - `sudo /opt/LiveBootUtils/lbu_cli.py update-sfs --auto-rebuild`

### Checksums and signatures

SFS components are tracked in a `SHA256SUMS` file, looked for in the
component directory and its parents (or set with `$SFS_CHECKSUM_FILE`). It
gets updated automatically when components are rebuilt or updated, also on
remote http/WebDAV servers (the checksum file is updated on the server, not
locally).

If a `SHA256SUMS.sig` signature file exists next to the checksum file, it is
re-created after updates with `ssh-keygen -Y sign`, using the ed25519 private
key given in `$SFS_SIGN_KEY` (or in `/etc/lbu/sfs-sign.key`, if the variable
is not set and that file exists):

- create a signing key: `ssh-keygen -t ed25519 -N "" -f ~/.ssh/sfs-cksum.key`
- for lbu to re-sign: `export SFS_SIGN_KEY=~/.ssh/sfs-cksum.key`
- to sign manually: `ssh-keygen -Y sign -f $SFS_SIGN_KEY -n file SHA256SUMS`

The signing conditions (a signing key available — `$SFS_SIGN_KEY` set or
`/etc/lbu/sfs-sign.key` existing — or `$SFS_SIGN_IGNORE` covering
the signature) are checked up-front, before `update-sfs`, `rebuild-sfs` or
`cp2sfs` start copying data or building, so that they fail early instead of
after the costly work is done.

On boot, the ramdisk verifies the signature with the `cksum_pkey=` parameter
(see [make-ramdisk](https://github.com/SFSLiveBoot/make-ramdisk)).

When the update source (a local directory or an http/WebDAV URL) has its own
`SHA256SUMS`, `update-sfs` only updates components listed in it, and checks
that their data matches the recorded checksums before replacing anything (a
component failing the check is not installed, the new file is kept as
`<name>.FAILED.<stamp>`). If the source also has `SHA256SUMS.sig`, its
signature is verified against `$SFS_SIGN_PUBKEY` (or `/etc/lbu/sfs-sign.pub`,
if the variable is not set and that file exists) — the ed25519 public key
either as key data ("ssh-ed25519 <base64>", like the `cksum_pkey=` parameter)
or as the path of a `.pub` file — and an invalid signature aborts the update.
Without a public key available, the checksums of retrieved files are still
verified, only the signature of the checksum file is not.
