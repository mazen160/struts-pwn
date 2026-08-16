# struts-pwn

A small Python proof-of-concept for Apache Struts 2 CVE-2017-5638 (S2-045) that sends a crafted multipart/form-data request to trigger OGNL evaluation and run a command on a vulnerable endpoint.

This repository is intentionally limited to calling out the vulnerability and verifying affected targets in a controlled lab environment. It is not a general-purpose web scanner or a production-grade exploitation framework.

## Scope

- Checks whether a target endpoint is likely vulnerable to CVE-2017-5638
- Runs a command on a vulnerable target and returns the command output
- Accepts either a single URL or a newline-delimited list of URLs

## Installation

This project is designed for Python 3. The only direct dependency is `requests`.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The `requirements.txt` file currently declares:

```text
argparse
requests
```

`argparse` is part of the Python standard library, while `requests` is the runtime dependency for the HTTP requests.

## Usage

### Check a single URL

```bash
python3 struts-pwn.py --check --url 'http://127.0.0.1:8080/struts2-showcase/index.action'
```

### Execute a command on a single URL

```bash
python3 struts-pwn.py --url 'http://127.0.0.1:8080/struts2-showcase/index.action' -c 'id'
```

### Check a list of URLs

```bash
python3 struts-pwn.py --check --list 'urls.txt'
```

### Execute a command against each URL in a list

```bash
python3 struts-pwn.py --list 'urls.txt' -c 'id'
```

## Safe reproduction in a contained environment

Use this tool only against targets that you own or are explicitly authorized to test.

A safe setup is:

- a disposable VM or container
- a purposely vulnerable Struts 2 application running on loopback or an isolated lab network
- firewall rules that prevent the lab target from being reachable from untrusted networks
- a dedicated file such as `urls.txt` containing only your lab endpoints

Example lab flow:

```bash
printf '%s\n' 'http://127.0.0.1:8080/struts2-showcase/index.action' > urls.txt
python3 struts-pwn.py --check --list 'urls.txt'
```

Do not point the tool at public-facing servers, production infrastructure, or third-party hosts without explicit approval. The script sends a crafted HTTP header intended to trigger the known OGNL evaluation bug and should be used only in a controlled test environment.

## Requirements

- Python 3.8+
- `requests`
- Access to a vulnerable Struts 2 target in a lab or approved testing environment

## Legal disclaimer

This project is provided for educational and ethical testing purposes only. Usage of `struts-pwn` against any target without prior mutual consent is not appropriate or lawful in many jurisdictions. It is the end user's responsibility to comply with local laws and organizational policies. The maintainers assume no liability for misuse or damage caused by this software.

## License

This project is licensed under the MIT License.

## Author

- Mazin Ahmed
- Website: https://mazinahmed.net
- Email: mazin AT mazinahmed DOT net
- Twitter: https://twitter.com/mazen160
- LinkedIn: http://linkedin.com/in/infosecmazinahmed
