Welcome to the Linux_configuration wiki!

關聯Debian Stretch的Vivaldi和Adobe Flash：
除了解壓Adobe官網上的壓縮包，並移動到指定位置以外，還需要把*.so文件移動到
/usr/lib/pepperflashplugin-nonfree/

對於其他發行版，則需要移動到

[Linux distro search paths for libpepflashplayer.so]
/opt/google/chrome/PepperFlash/libpepflashplayer.so # google
/usr/lib/pepperflashplugin-nonfree/libpepflashplayer.so # debian/ubuntu
/usr/lib/PepperFlash/libpepflashplayer.so # arch/slack
/usr/lib/chromium/PepperFlash/libpepflashplayer.so # openSuse 32-bit
/usr/lib64/chromium/PepperFlash/libpepflashplayer.so # openSuse 64-bit
/usr/lib/pepflashplugin-installer/libpepflashplayer.so # ppa:skunk/pepper-flash
/usr/lib/chromium-browser/PepperFlash/libpepflashplayer.so # rosa/mandriva 32-bit
/usr/lib64/chromium-browser/PepperFlash/libpepflashplayer.so # rosa/mandriva 64-bit

參見https://forum.vivaldi.net/topic/11772/cannot-install-flashplayer-plugin/4