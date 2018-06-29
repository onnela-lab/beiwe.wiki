The `mano` library lets you write applications that interact with the Beiwe Research Platform. You can request lists of studies, users, device settings, and download files (with or without encryption). See the [**mano**](https://github.com/harvard-nrg/mano) library main page for more instructions.

Some updates for Mac OSX and Python 3 below.

Installing `pipenv`:

```bash
brew install pipenv
git clone https://github.com/harvard-nrg/mano.git
cd mano
pipenv install --skip-lock
```
Encrypting the keyring:

```bash
pipenv shell
crypt.py --encrypt ~/.nrg-keyring.json --output-file ~/.nrg-keyring.enc
```

