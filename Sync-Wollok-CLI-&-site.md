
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
- upload public keys as Deploy Key on each repository (`Settings > Deploy Keys`)
  - https://github.com/uqbar-project/wollok-cli/settings/keys, Add Deploy Key, **Title:** Github Actions Deploy Key, copy the public key, don't forget to click on `Allow write access`
  - https://github.com/uqbar-project/wollok-site/settings/keys, same procedure

- la clave privada se encriptó con una password mediante `travis encrypt-file`, eso generó los dos archivos `.enc` que se guardaron en github
- la password con la que se encriptó se guardó mediante `travis encrypt` que agregó una configuración `env:global:secure` que en el build de travis se asigna a una variable de entorno `travis_key_password` con la que se desencriptan los archivos que contienen la clave privada
- en el archivo `ssh_config` están las dos configuraciones: wollok_cli y wollok_site, que permiten que clonemos los repos utilizando esos usuarios creados específicamente haciendo

```bash
git clone git@wollok_site:uqbar-project/wollok-site.git
```

- eso permite hacer push a ambos repositorios una vez generados los nuevos jars y los wollokdoc de la biblioteca de Wollok
