## ¿Por qué el juego no me abre?
### ¿Por qué no me funcionan los mods de la workshop?
Si compraste el juego desde Steam es común que el juego no te abra correctamente o los mods de la Workshop no funcionen así que puedes seguir estos pasos:

1. Abre la carpeta raíz del juego desde **Steam** *(Clic der -> Administrar > Ver archivos locales)* y cierra completamente la Aplicación de **Steam**, retrocede una carpeta, debes quedar en la carpeta **common** Renombra la carpeta del juego con el nombre `guigubahuang`.
2. Retrocede una carpeta más; debes quedar en **steamapps** y buscar el archivo `appmanifest_1468810.acf` y ábrelo con el editor de texto de tu preferencia. **A continuación debes dejar esta línea así:**
```acf
"installdir"		"guigubahuang"
```
3. Guarda los cambios en el archivo y vuelve a abrir la aplicación de **Steam**; si lo hiciste correctamente, el juego debería abrirse.
### Solo usuarios de Linux
4. Si eres un usuario de Linux y aún no te abre *(Clic der > Propiedades)*, deberás añadir a los parámetros de lanzamiento:
```shell
WINEDLLOVERRIDES="version.dll=n,b" %command%
```
## ¿Cómo instalar el mod?
1. Lo primero es descargar el [mod](https://github.com/ChrisTVH/Tale-of-Immortal-Spanish/releases/) después vamos a la carpeta raíz del juego *(Clic der -> Administrar > Ver archivos locales)*.
2. Buscamos la carpeta **ModExportData** y descomprimimos el **zip** dentro; debería quedar así:
```shell
ModExportData/
└── Mod_pzAi9g
```
3. Abrir el juego, ponerlo en inglés y si es necesario ir a Mods Locales y activarlo.

