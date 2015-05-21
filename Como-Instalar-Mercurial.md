
![logo](https://avatars0.githubusercontent.com/u/11861599?v=3&s=200)

# Pasos para instalar Mercurial

## En la terminal de nuestro Linux escribimos las siguientes lineas de comando

```
sudo apt-get install mercurial`
sudo apt-get python-pip 
sudo apt-get python-dev
sudo pip install hg-git
```

## Generamos el archivo de configuración con gedit

**En la terminal de Linux colocamos:**

_"gedit .hgrc" nos manda a un editor_
```
[ui]
username= nombre y apellido <email>

[extensions]
hg ext.bookmarks=
hg git=/usr/local/lib/python2.7/dist-packages/hggit

[auth]

git.prefix=*
gitusername= nuestro usuario de github
git.password=(colocar acá el código generado)
```

##Como generar el git.password

* Entrar en nuestro perfil de github a settings

* En la barra izquierda de nuestro perfil ingresamos a Personal access tokens

* Click en generate new token

**Luego:**

* Tildamos todas las opciones colocamos un nombre en token description y le damos click a generate token. Nos genera un código que es el que tenemos que usar en el archivo generado previamente con gedit.

##Bajar el repositorio a nuestra PC

**En la terminal de linux colocamos el siguiente comando**

`hgclone git+https://github.com/institutopascal/sandbox.git`

_A modo de ejemplo aquí descargamos /institutopascal/sandbox.git esto ultimo debería ser remplazado por el repositorio que deseamos bajar_