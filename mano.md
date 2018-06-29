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
``

