# NS TOOL (`mr_ns_tools`)

Version: `1.2.3`

Command-line utility for multi-threaded workflow execution, log formatting, proxy handling, and session management in Termux and Linux environments.

Repository: [https://github.com/gibonm005-bot/NS-TOOL](https://github.com/gibonm005-bot/NS-TOOL)

## Requirements

- Python 3.8 or higher
- Git
- Packages listed in `requirements.txt` (`requests`, `colorama`, `fake-useragent`)

## Setup Command

```bash
termux-setup-storage
pkg update -y && pkg upgrade -y
pkg install git python -y
git clone https://github.com/gibonm005-bot/NS-TOOL.git $HOME/NS-TOOL
cd $HOME/NS-TOOL
pip install -r requirements.txt
chmod +x mr_ns_tools
