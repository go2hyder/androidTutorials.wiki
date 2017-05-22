Open android studio
file-->new-->new project
enter app name and package name
click next
select layout
click finish

connect device
click run

change app icon

create app icon in https://romannurik.github.io/AndroidAssetStudio/icons-launcher.html#foreground.type=image&foreground.space.trim=1&foreground.space.pad=0&foreColor=rgba(96%2C%20125%2C%20139%2C%200)&backColor=rgb(96%2C%20125%2C%20139)&crop=0&backgroundShape=none&effects=none&name=ic_launcher

goto res-->mipmap-->rightclick and open file location-->replace icons

androidManifest.xml-->android:roundIcon="@mipmap/ic_launcher"
