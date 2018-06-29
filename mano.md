The `mano` library that lets you write applications that interact with the Beiwe Research Platform. You can request lists of studies, users, device settings, and download files (with or without encryption).

Installing `pipenv` on Mac OSX:

```bash
brew install pipenv
git clone https://github.com/harvard-nrg/mano.git
cd mano
pipenv install --skip-lock
```
Then time to encrypt the keyring:

```bash
pipenv shell
crypt.py --encrypt ~/.nrg-keyring.json --output-file ~/.nrg-keyring.enc
```
See the [**mano**](https://github.com/harvard-nrg/mano) library main page.
