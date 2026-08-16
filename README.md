# Shelly's Cool Home Page (2002)

A family photo site from 2002, archived and put back online.

The site itself is private. Everything in `enc/` (pages, photos, music) is
AES-256-GCM ciphertext; the key is derived in the browser from a password with
PBKDF2-SHA256 (250,000 iterations) and never leaves the visitor's machine.
Without the password this repository is a directory of random bytes, and there
is no server-side component to ask, bypass, or leak it.

## Layout

| Path              | What it is                                                |
| ----------------- | --------------------------------------------------------- |
| `index.html`      | The password screen, the decryptor, and the viewer         |
| `enc/manifest.bin`| `salt(16) \|\| iv(12) \|\| ciphertext` of the file listing |
| `enc/0001` …      | One encrypted file each: `iv(12) \|\| ciphertext`          |

Opaque numeric names, so even the original filenames stay encrypted.

## Viewing

Open the site, enter the password, and it renders as it did in 2002: the same
pages, colors and photos, and the background music each page used to play
through `<BGSOUND>`. Two things are new, because 2002 assumptions no longer
hold. The MIDI files are also served as MP3, since no current browser plays
MIDI. And clicking a photo opens it at full resolution, which the original
pages never did even though the files were always 640x480 or larger.

## Rebuilding

The plaintext source and the build scripts are kept offline, out of this
repository, by design.
