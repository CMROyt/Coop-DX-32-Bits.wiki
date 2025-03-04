Welcome to the Coop-DX-32-Bits wiki!

Para compilar la version de 32 bits ay que descargar la version de termux de 32 Bits : https://github.com/termux/termux-app/releases/download/v0.118.1/termux-app_v0.118.1+github-debug_armeabi-v7a.apk 

Si eres de Samsung y te sale (Esta app no es compatible con la Version de Android) La compilacion no funciona
Si te sale un Error de (Make bad file) sigue compilando solo sal de la app de de termux en la notficaciones 
Si te sale un Error de (32 bits and 64 bits) la compilacion se quedara en el directorio de Coop DX es que tu telefono no puede compilarlo

(si te sale nada de esto sigue)

pon : pkg upgrade -y

despues de que termine pon : termux-setup-storage para darle permisos de almacenamiento

pon : pkg remove libglvnd
pkg install git wget make python getconf zip  \
apksigner clang binutils libglvnd-dev aapt which (si te sale con un signo de dolar en rojo cuando se compile no funcionar entonces intentalo esta que te salga asi)

pon : git clone --recursive \
https://github.com/ManIsCat2/sm64coopdx.git para copiar los archivos del repositorio

(Aqui no apoyamos la pirateria para conseguir la rom de mariano 64 consiguela en google o en otro lado) 

pon : cp /storage/emulated/0/baserom.us.z64 \
sm64coopdx/baserom.us.z64
cd sm64coopdx

si te sale todo bien estaras en el directorio de sm64coopdx

luego de esto todo lo restante es sin intenet

pon : make -j$(nproc) para compilar el juego
y finalmente pon : cp build/us_pc/sm64coopdx.apk /storage/emulated/0 

y felicidades tienes coop dx para 32 bits yipeee

