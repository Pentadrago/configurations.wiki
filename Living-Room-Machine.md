# nVidia and DPI on the TV

create file _/etc/X11/xorg.conf.d/20-nvidia-dpi.conf_

with content

> Section "OutputClass"

>   Identifier "nvidia dpi settings"

>   MatchDriver "nvidia-drm"

>   Option "UseEdidDpi" "False"

>   Option "DPI" "96 x 96"

> EndSection