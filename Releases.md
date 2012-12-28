Clojars offers two repositories, Classic and Releases. Inclusion in
the Classic repository has practically no restrictions--anyone may
sign up for an account and publish their project's artifacts to it on
a first-come-first-serve basis. Releases is intended to be a middle
ground in between the anything-goes nature of the Classic repository
and the bureaucracy of the Maven Central repository.

The URL for Classic is `http://clojars.org/repo/` while Releases is
found at `http://releases.clojars.org/repo/` and hosted on Amazon S3
for improved reliability.

Releases enforces a few restrictions:

* Snapshot versions are not allowed. Adding repositories containing
  snapshots can have adverse affects upon dependency resolution time
  and can introduce unexpected results in the context of version
  ranges. If you need snapshots, you can add the Classic repository
  explicitly, but it should not be available by default.

* Projects must declare a description, license, and URL.

* All files must be signed by a PGP key listed as being owned by
  someone who has access to the project's [group](Groups).

If you publish to Clojars using
[Leiningen 2](https://github.com/technomancy/leiningen/blob/master/doc/DEPLOY.md),
it will warn you when you haven't declared the necessary metadata and
will also attempt to sign files as they are being deployed.

## Promotion

There is no way to deploy directly to the releases repository;
artifacts are promoted from the classic repository. Once you've
deployed to Classic using `lein deploy clojars` or another method, you
can visit the project's page in the web UI; for example the project is
at https://clojars.org/slamhound.

If you are logged in, you should see a "promotion" section. If the
project is qualified for promotion, a `Promote` button will be
visible. If not, it will show a list of reasons why it's not qualified.

## Signing and keys

If you have a PGP key pair already, visit the
[profile page](https://clojars.org/profile) and include it in your
profile so that the files you sign can be checked against it.

If you don't have a key yet, you may need to install
[GPG](http://gnupg.org) first. Use your package manager, or if you are
on Mac OS X you can use the installer from
[gpgtools.org](https://www.gpgtools.org/). Eventually you may want to
configure `gpg-agent` to
[cache your passphrase](http://www.debian-administration.org/article/Using_gnupg-agent_to_securely_retain_keys)
if your OS doesn't set it up for you, but it's optional.

Once it's installed generate a key pair with `gpg --gen-key`. The
default settings are pretty good, though it's recommended to make it
expire in a year or two. Be sure to pick a strong passphrase. Next
find your key ID. It's the 8-character part after the slash on the
line beginning with "pub":

    $ gpg --list-keys

                ↓↓↓↓↓↓↓↓
    pub   2048R/77E77DDC 2011-07-17 [expires: 2014-07-16]
    uid                  Phil Hagelberg <technoma...@gmail.com>
    sub   2048R/39EFEE7D 2011-07-17

Then you can show it with `gpg --export -a $KEY_ID`. Grab that
(including the `-----BEGIN PGP PUBLIC KEY BLOCK-----` parts) and paste
it into your Clojars profile.
