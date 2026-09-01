## ¿Por qué no abre el juego?
### ¿Por qué no funcionan los mods de Steam Workshop?
Si compraste el juego en Steam, es posible que no se inicie correctamente o que los mods de Steam Workshop no funcionen. Para solucionarlo, sigue estos pasos:
1. Abre la carpeta raíz del juego desde Steam: haz clic derecho sobre el juego y selecciona **Administrar > Ver archivos locales**. Cierra Steam por completo y retrocede una carpeta hasta llegar a `common`. Renombra la carpeta del juego como `guigubahuang`.
2. Retrocede una carpeta más hasta llegar a `steamapps`. Busca el archivo `appmanifest_1468810.acf` y ábrelo con un editor de texto. Asegúrate de que esta línea quede exactamente así:
   ```acf
   "installdir"		"guigubahuang"
   ```
3. Guarda los cambios y vuelve a abrir Steam. Si realizaste correctamente los pasos anteriores, el juego debería iniciarse y los mods de Workshop deberían funcionar.
### Solo para usuarios de Linux
4. Si utilizas Linux y el juego todavía no se inicia, abre sus propiedades desde Steam y añade el siguiente parámetro de lanzamiento:
   ```shell
   WINEDLLOVERRIDES="version.dll=n,b" %command%
   ```
## ¿Cómo instalar el [mod](https://github.com/ChrisTVH/TL-Spanish/releases/)?
1. Descarga el [mod](https://github.com/ChrisTVH/TL-Spanish/releases/) y abre la carpeta raíz del juego desde Steam mediante **Administrar > Ver archivos locales**.
2. Busca la carpeta `ModExportData` y extrae el archivo ZIP dentro de ella. La estructura debe quedar así:
   ```text
   ModExportData/
   └── Mod_pzAi9g/
   ```
3. Abre el juego y, si es necesario, activa el mod desde la sección **Mods locales**.
4. Selecciona Español en la Configuración y reinicia el juego.