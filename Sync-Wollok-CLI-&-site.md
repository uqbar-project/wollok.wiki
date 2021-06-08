
### Useful links

- [Article based on Travis](http://markbucciarelli.com/posts/2019-01-26_how-to-push-to-github-from-travis-ci.html)
- [SSH Config - Stack overflow post](https://stackoverflow.com/questions/2419566/best-way-to-use-multiple-ssh-private-keys-on-one-client)

## How the solution works

- `wollok-cli-bot` & `wollok-site-bot` are github machine users, linked to `wollokcli@gmail.com` & `wolloksite@gmail.com` accounts
- define public & private keys for each of the users

```bash
> ssh-keygen -t rsa -b 4096 -C wolloksite@gmail.com
Generating public/private rsa key pair.
Enter file in which to save the key (/home/dodain/.ssh/id_rsa): wolloksite_rsa
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in wolloksite_rsa
Your public key has been saved in wolloksite_rsa.pub
The key fingerprint is:
SHA256:..... wolloksite@gmail.com
The key's randomart image is:
+---[RSA 4096]----+
...
+----[SHA256]-----+

# same for wollokcli
ssh-keygen -t rsa -b 4096 -C wollokcli@gmail.com
```

- `.gitignore` ignores `wolloksite_rsa`, `wolloksite_rsa.pub`, `wollokcli_rsa` and `wollokcli_rsa.pub` files
- upload public keys as Deploy Key on each repository
  - [Settings > Deploy Keys for Wollok CLI](https://github.com/uqbar-project/wollok-cli/settings/keys), Add Deploy Key, **Title:** Github Action Public Key for wollok-site bot, copy the public key, don't forget to click on `Allow write access`, Save
  - [Settings > Deploy Keys for Wollok site](https://github.com/uqbar-project/wollok-site/settings/keys), same procedure

- private key should be encrypted and pushed to Wollok github repository

```bash
openssl enc -aes-128-ctr -K $KEY -iv $IV -d -in wollokcli_rsa -out wollokcli_key.enc

openssl enc -aes-128-ctr -K $KEY -iv $IV -d -in wolloksite_rsa -out wolloksite_key.enc
```

Choose your `$KEY` with an 32-hexadecimal long number (0123456789abcdef0123456789abcdef)
Same for `$IV`, it should have 32 positions.

- Add both `$KEY` and `$IV` as repository secrets. Go to [this page](https://github.com/uqbar-project/wollok/settings/secrets/actions), and click on `New repository secret` on the right corner (up). On name, we use `WOLLOK_CLI_KEY`, `WOLLOK_CLI_IV`, `WOLLOK_SITE_KEY` and `WOLLOK_SITE_IV`, copy the corresponding values defined previously)

- We decrypt `enc` files using credentials stored as repository secrets on `build.yml`

## Maven Settings file

We encrypt `settings.xml` using

```bash
openssl enc -aes-256-cbc -pbkdf2 -in settings.xml -out settings.xml.enc -pass pass:$PASSWORD
```

Then it is decrypted on `build.yml` according to the `SETTINGS_GPG_TOKEN` as repository secret (you must store `$PASSWORD` chosen in that secret before).

## Github config

`ssh_config` adds a wollok_site and a wollok_cli config, in order to clone / push as different users:

```bash
git clone git@wollok_site:uqbar-project/wollok-site.git
```
