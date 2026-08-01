# ovos-tools

Command-line helper scripts for OpenVoiceOS (OVOS) systems, such as raspOVOS. The
scripts manage OVOS packages, inspect installed plugins and skills, control the
messagebus, and collect support data.

## Install

Copy the scripts into place on an OVOS system:

```bash
sudo cp usr/local/bin/* /usr/local/bin/
sudo cp usr/libexec/* /usr/libexec/
sudo cp .bash_aliases .bashrc ~/
```

raspOVOS images already include these scripts.

## Usage

Run `ovos-help` to list all available commands:

```
$ ovos-help

OVOS Tool COMMANDs:
  ovos-config            Manage your local OVOS configuration files
  ovos-listen            Activate the microphone to listen for a command
  ovos-speak  <phrase>   Have OVOS speak a phrase to the user
  ovos-say-to <phrase>   Send an utterance to OVOS as if spoken by a user
  ...
```

Common commands:

- `ls-skills`, `ls-stt`, `ls-tts`, `ls-tx`, `ls-ww`: list installed skills, STT,
  TTS, translation, and wake-word plugins.
- `ovos-update [TAG] [pip-args...]`: update installed `ovos-*` packages using
  the constraints file for the given release tag. The default tag comes from
  `/opt/ovos/tag`, or falls back to `alpha`.
- `ovos-reset-brain`: uninstall all installed skills after confirmation.
  Configuration files and pipeline plugins are not affected.
- `ovos-support`: build a troubleshooting package from logs and
  configuration files. The script prompts before each item, and redacts
  keys, tokens, passwords, Wi-Fi passphrases, MAC addresses, and
  latitude/longitude values from the text files it collects.
- `ovos-commands`: print usage examples for installed skills, matched to
  the configured language.

The `usr/libexec/` scripts are system helpers, not meant to run directly.

They include the systemd entry points for the OVOS messagebus, audio,
GUI, PHAL, and skills services. They also include bus-signal senders for
events such as reboot, shutdown, and SSH state changes.

## Related projects

- [OpenVoiceOS/ovos-releases](https://github.com/OpenVoiceOS/ovos-releases):
  the constraints files that `ovos-update` reads.
- [OpenVoiceOS/ovos-core](https://github.com/OpenVoiceOS/ovos-core): the
  assistant core these tools manage.
- [OpenVoiceOS/raspOVOS](https://github.com/OpenVoiceOS/raspOVOS): the
  reference OS image that ships these scripts by default.

## License

Apache License 2.0. See the license headers in individual scripts under
`usr/libexec/`.
