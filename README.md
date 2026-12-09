# ZADA Log mirror

A nightly copy of ZADA's public transparency logs, kept outside the server that runs them.

Each folder is one log, named by its origin (the name inside every checkpoint and proof):

- `checkpoint`: the log's latest signed tree head at the time of the copy
- `tile/`: the hash tiles and entry tiles (C2SP tlog-tiles layout)
- `log-public-key.pem`: the key the copy was checked against
- `mirror-status.json`: size, root and time of the last verified copy

A folder is only updated after the whole copy was proved against the signed checkpoint: every entry hashes to its
leaf, every tile to the tiles below it, and the root of all leaves equals the signed root. The git history of this
repository is the record of how each log grew; it is never rewritten.

Check a folder yourself (Python 3, no packages):

    python3 zada_log_mirror.py --verify-dir <folder> <origin> <public key, raw base64>

The script is `zada-log/mirror/zada_log_mirror.py` in ZADA's infrastructure repository. Take the public key from
ZADA's published trust files, not from this repository: a copy cannot vouch for itself.
