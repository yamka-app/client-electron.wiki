TLS key logging is a feature of the client that allows you to sniff every bit of traffic that it sends to and receives from the back end for troubleshooting or reverse-engineering the Sweet protocol (yup, that's the name) because I'm lazy and there are no official docs (yet!). When enabled in `User Settings -> Developers` it logs keys to the file specified by the `SSLKEYLOGFILE` environment variable in the standard SSL key log format.

To make use of this file, open your favorite packet analyzer that supports TLS decoding and decryption (e.g. Wireshark) and specify that file.  This option is accessible in Wireshark under `Edit -> Preferences -> Protocols -> TLS -> (Pre)-Master-Secret log filename`.

The Sweet protocol operates on the 1746th port.

**Warning!** This option allows any user or program that has access to the key log file to decrypt your session. Information such as your passwords, tokens, e-mails, group messages and files, avatars, friends and pretty much everything except for direct messages is sent in plaintext over TLS, and thus **enabling this option is highly discouraged if you aren't planning on debugging the protocol**. You are advised to turn it off as soon as you're done.

### What if I want to decrypt voice data too?
Tasty data is sent encrypted with a separate AES-128 key (except for some special cases, look in the source code or wait for docs) and sent over UDP on the 1747th port. This key is either:
  - sent in plaintext in a VoiceJoin packet (for group channels);
  - sent in plaintext over a Salty E2EE session (for direct channels). Salty keys are stored somewhere near the config file. Wait for docs or read the code and figure it out yourself.