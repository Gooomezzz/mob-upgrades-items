# MOB HUNT ITEM UPGRADES
Mod para Minecraft Java 1.21.1 con NeoForge. Mata al mob objetivo y el objeto de tu mano principal evoluciona.

## 1. Conseguir el JAR con GitHub (sin instalar nada)
1. Crea una cuenta en github.com y pulsa **New repository** (público o privado, da igual).
2. Sube TODO el contenido de esta carpeta al repositorio (arrastra los archivos a la página del repo, incluida la carpeta oculta `.github`).
   Si no se ve `.github`, comprueba que se ha subido `.github/workflows/build.yml`.
3. Ve a la pestaña **Actions**. Se lanzará solo el workflow "Build mod JAR" (o pulsa **Run workflow**).
4. Cuando termine (marca verde, 2-4 minutos), entra en esa ejecución y baja de **Artifacts** el archivo `mob-hunt-item-upgrades-jar`.
5. Descomprime ese zip: dentro está `mob_hunt_item_upgrades-1.0.0.jar`.

Si sale una X roja, abre la ejecución, copia el error y pásamelo para corregirlo.

## 2. Instalar
- Minecraft Java **1.21.1** + **NeoForge 21.1.x**.
- Copia el JAR en la carpeta `mods` (`%appdata%\.minecraft\mods`).
- En multijugador, el mod debe estar en el servidor y en todos los clientes.

## 3. Cómo se juega
- Siempre tienes un mob objetivo en el HUD. Mátalo con el objeto que quieras mejorar **seleccionado en la mano principal**.
- Se mejora toda la pila. Si el resultado apila menos, el sobrante va al inventario o al suelo.
- Los objetos mejorables muestran **UPGRADABLE** bajo su nombre.
- Las armaduras se mejoran sosteniendo la pieza en la mano, no llevándola puesta.
- Si mueres, conservas objetivo y progreso.
- Comando de operador para probar: `/mobhunt skip` (cambia tu objetivo).

## 4. Configuración
Menú Mods > Mob Hunt Item Upgrades > Configurar, o los archivos `mobhunt-client.toml` y `mobhunt-server.toml`:
HUD (activar, posición, offset, tamaño), sonidos, partículas, dificultad, mobs desactivados, mobs de otros mods.

## 5. Compilar en tu PC (opcional)
Java 21 y Gradle 8.10+: `gradle build`. El JAR sale en `build/libs`.
