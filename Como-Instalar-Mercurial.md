
![logo](https://avatars0.githubusercontent.com/u/11861599?v=3&s=200)

# Pasos para instalar Mercurial

## En la terminal de nuestro Linux escribimos las siguientes lineas de comando

*elemento **sudo apt-get install mercurial**

*elemento **sudo python-pip y python-dev**

*elemento **sudo pip install hg-git**

## Generamos el archivo de configuracion con gedit

**En la terminal de Linux colocamos:**

_"gedit .hgrc" nos manda a un editor_

`[ui]
username= nombre y apellido <email>

[extensions]
hg ext.bookmarks=
hg git=/usr/local/lib/python2.7/dist-packages/hggit

[auth]

git.prefix=*
gitusername=reingart
git.password=(colocar aca el codigo que nos da al entrar en los siguientes pasos: perfil de github, settings, personal access token, generate new token.)`

paso 3

hgclone git+https://github.com/institutopascal/sandbox.git

