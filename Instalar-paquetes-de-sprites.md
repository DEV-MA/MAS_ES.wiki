# Tabla de contenido
* [Instalando paquetes de sprites](https://github.com/DEV-MA/MAS_ES/wiki/Instalar-paquetes-de-sprites#instalando-paquetes-de-sprites)
* [Usando los sprites en el juego](https://github.com/DEV-MA/MAS_ES/wiki/Instalar-paquetes-de-sprites#usando-los-sprites-en-el-juego)

# Instalando paquetes de sprites

Instalar estos paquetes de sprites se hace del mismo modo que si se actualiza de forma manual el mod.
1. Descarga el paquete de sprites básico desde nuestra [página](https://papuweb.wixsite.com/monikaafterstoryesp).
2. Dentro del archivo .zip encontrarás varias carpetas cada una con el nombre del respectivo spritepack, y dentro de ellas hay otra carpeta llamada `mod_assets`. Simplemente copia la carpeta `mod_assets` del paquete que quieras instalar a la carpeta `game` que esta localizada en el directorio `ddlc` de tu instalación de MAS. Recuerda instalar los sprites con **el juego cerrado.**

### Problemas con la instalación

1. ¿Seguro que copiaste la carpeta `mod_assets` del spritepack que querias instalar en `game`? No debe de haber ninguna carpeta como `autor-spritepackname`en `game`o `mod_assets`.
    1. **Si** - borra la carpeta `autor-spritepackname` de `game` o `mod_assets` y copia la carpeta `mod_assets` del spritepack en `game`, intenta regalar de nuevo.
    2. **No** - continua al paso 2.
2. ¿El `log/spj.txt` lista los sprites que querías regalar? (Haz clic [aquí]() por si no sabes de que estamos hablando). 
    1. **Si** - continua al paso 3.
    2. **No** - verifica que has instalado el contenido del spritepack en `game` correctamente y si lo instalaste mientras MAS estaba abierto, despídete y vuelve a cargar el juego.
3. ¿`log/spj.txt` contiene alguna línea con ERROR? Si ya has hecho esto y los sprites siguen sin aparecer en el log, ponte en contacto con nosotros.
    1. **Si** - verifica que has instalado correctamente el contenido del spritepack en `game` e inténtalo de nuevo. Si ya has hecho esto y siguen apareciendo errores, ponte en contacto con nosotros.
    2. **No** - continua al paso 4.
4. ¿Estás añadiendo un spritepack de peinados?
    1. **Si** - Los peinados no se pueden regalar, deberían estar ya desbloqueados a menos que el creador del spritepack utilice un código personalizado para desbloquearlos. Puedes encontrar los peinados desbloqueados en `Hey, Monika... > Apariencia... > ¿Puedes cambiar tu peinado?`
    2. **No** - continua al paso 5.
5. ¿Copiaste los archivos de la carpeta `gifts` a tu carpeta `characters`?
    1. **Si** - ponte en contacto con nosotros por [discord](https://github.com/DEV-MA/MAS_ES#bugs-y-sugerencias).
    2. **No** - copia los archivos de la carpeta `gifts` a la carpeta `characters`.

# Usando los sprites en el juego

Cada sprite de un spritepack tiene un `giftname` asignado. Los archivos .gift con el nombre adecuado deben estar en la carpeta `gifts` del spritepack. **NOTA: No todos los sprites pueden ser desbloqueados de este modo.**