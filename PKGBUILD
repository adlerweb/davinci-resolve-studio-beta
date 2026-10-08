# Contributor: Muflone http://www.muflone.com/contacts/english/
# Contributor: Alex S. <shantanna_at_hotmail_dot_com>
# Contributor: Jonathon Fernyhough <jonathon_at_manjaro_dot_org>
# Contributor: Florian Knodt <aur_at_adlerweb_dot_info>

# Hardware support is limited. Nvidia cards should work fine.
# If you're running a hybrid setup, try with primusrun/optirun.

# This was originally written by Daniel Bermond in blackmagic-decklink-sdk pkgbuild
# It is sufficient to just replace _downloadid and possibly _referid to correspond
# new release version. It can be obtained using Developer Tools→Network on
# https://www.blackmagicdesign.com/de/support/. Look for an URL like
# https://www.blackmagicdesign.com/api/register/de/download/XXX
# where XXX is _downloadid and Referer containing _referid
pkgver=21.2.1
pkgrel=1
_downloadid='17d8525146cd4ec882787510c5199859'
sha256sums=('e2c35f53e9987f9d5271da7c1d10ab4a4ff3693ad3f2b44476dee7474465b795'
            'f17236fd68cead727c647bc31404e402922cdd491df5526f4b62364cbef9d3b8'
            '6adeb6949cb3c2dc80252eed5dbf79510edfb35e431883da325eb04d59ad5ed5'
            'fa25753831b854a9507d72fcd32acfa4d2e968a52ca19ce17b6abfbb9e77dbc0'
            '85a848ee5437c46da44a5c0a9395b4d2d845c6562214e85566649b65e80e06cc')


_referid='257ac6878ddf40dc8c8b72c3b65c0de3'
_siteurl="https://www.blackmagicdesign.com/api/register/us/download/${_downloadid}"

_useragent="User-Agent: Mozilla/5.0 (X11; Linux ${CARCH}) Gecko/20100101 Firefox/152.0"

_reqjson="{\"platform\":\"Linux\",\"policy\":true,\"product\":{\"name\":\"DaVinci Resolve Studio\"},\"country\":\"us\",\"downloadOnly\":true,\"origin\":\"www.blackmagicdesign.com\"}"

_reqjson="$(  printf '%s' "$_reqjson"   | sed 's/[[:space:]]\+/ /g')"
_useragent="$(printf '%s' "$_useragent" | sed 's/[[:space:]]\+/ /g')"
_useragent_escaped="${_useragent// /\\ }"

_srcurl="$(curl \
            -s \
            -H 'Host: www.blackmagicdesign.com' \
            -H 'Accept: application/json, text/plain, */*' \
            -H 'Origin: https://www.blackmagicdesign.com' \
            -H "$_useragent" \
            -H 'Content-Type: application/json;charset=UTF-8' \
            -H "Referer: https://www.blackmagicdesign.com/support/download/${_referid}/Linux" \
            -H 'Accept-Encoding: gzip, deflate, br' \
            -H 'Accept-Language: en-US,en;q=0.9' \
            -H 'Authority: www.blackmagicdesign.com' \
            --data-ascii "$_reqjson" \
            --compressed \
            "$_siteurl")"

DLAGENTS=("https::/usr/bin/curl \
            -gqb '' -C - --retry 3 --retry-delay 3 \
            -H Upgrade-Insecure-Requests:\ 1 \
            -H ${_useragent_escaped} \
            -H Accept:\ text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8 \
            -H Accept-Language:\ en-US,en;q=0.9 \
            -o %o \
            --compressed \
            %u")

_pkgname=resolve
pkgname=davinci-resolve-studio
pkgdesc='Professional A/V post-production software suite from Blackmagic Design. Studio edition, requires license key or license dongle.'
arch=('x86_64')
url="https://www.blackmagicdesign.com/support/family/davinci-resolve-and-fusion"
license=('LicenseRef-Commercial')
depends=('glu' 'fuse2' 'opencl-driver' 'qt5-x11extras' 'qt5-svg'
         'qt5-quickcontrols2' 'qt5-multimedia' 'libxcrypt-compat' 'xmlsec'
         'java-runtime' 'ffmpeg4.4' 'gst-plugins-bad-libs' 'python-numpy' 
         'tbb' 'apr-util' 'luajit' 'libc++' 'libc++abi')
makedepends=('libarchive' 'xdg-user-dirs' 'patchelf')
conflicts=('davinci-resolve-studio-beta' 'davinci-resolve' 'davinci-resolve-beta')
_archive_name=DaVinci_Resolve_Studio_${pkgver}_Linux
_archive=${_archive_name}.zip
source=("${_archive}"::"$_srcurl"
        "davinci-control-panels-setup.sh"
        "davinci-resolve.sysusers.conf"
        "davinci-resolve.tmpfiles.conf"
        "davinci-resolve.udev.rules")
install="${pkgname}.install"
options=('!strip')

prepare() {
  chmod u+x "./DaVinci_Resolve_Studio_${pkgver}_Linux.run"
  "./DaVinci_Resolve_Studio_${pkgver}_Linux.run" --appimage-extract

  # Fix permission to all files and dirs
  chmod -R u+rwX,go+rX,go-w "squashfs-root"

  pushd "squashfs-root/share/panels"
  tar -zxf dvpanel-framework-linux-x86_64.tgz
  chmod -R u+rwX,go+rX,go-w "lib"
  mv *.so "${srcdir}/squashfs-root/libs"
  mv lib/* "${srcdir}/squashfs-root/libs"
  popd

  rm -rf squashfs-root/installer squashfs-root/installer* squashfs-root/AppRun squashfs-root/AppRun* squashfs-root/.ddm

  while IFS= read -r -d '' _file; do
    chmod 0755 "${_file}"
  done < <(find "squashfs-root" -type d -print0)

  while IFS= read -r -d '' _file; do
    [[ -f "${_file}" && $(od -t x1 -N 4 "${_file}") == *"7f 45 4c 46"* ]] || continue
    chmod 0755 "${_file}"
  done < <(find "squashfs-root" -type f -print0)

  # Prepare list of paths for patchelf
  _patchelf_paths=(
      "libs"
      "libs/plugins/sqldrivers"
      "libs/plugins/xcbglintegrations"
      "libs/plugins/imageformats"
      "libs/plugins/platforms"
      "libs/Fusion"
      "plugins"
      "bin"
      "BlackmagicRAWSpeedTest/BlackmagicRawAPI"
      "BlackmagicRAWSpeedTest/plugins/platforms"
      "BlackmagicRAWSpeedTest/plugins/imageformats"
      "BlackmagicRAWSpeedTest/plugins/mediaservice"
      "BlackmagicRAWSpeedTest/plugins/audio"
      "BlackmagicRAWSpeedTest/plugins/xcbglintegrations"
      "BlackmagicRAWSpeedTest/plugins/bearer"
      "BlackmagicRAWPlayer/BlackmagicRawAPI"
      "BlackmagicRAWPlayer/plugins/mediaservice"
      "BlackmagicRAWPlayer/plugins/imageformats"
      "BlackmagicRAWPlayer/plugins/audio"
      "BlackmagicRAWPlayer/plugins/platforms"
      "BlackmagicRAWPlayer/plugins/xcbglintegrations"
      "BlackmagicRAWPlayer/plugins/bearer"
      "Onboarding/plugins/xcbglintegrations"
      "Onboarding/plugins/qtwebengine"
      "Onboarding/plugins/platforms"
      "Onboarding/plugins/imageformats"
      "DaVinci Control Panels Setup/plugins/platforms"
      "DaVinci Control Panels Setup/plugins/imageformats"
      "DaVinci Control Panels Setup/plugins/bearer"
      "DaVinci Control Panels Setup/AdminUtility/PlugIns/DaVinciKeyboards"
      "DaVinci Control Panels Setup/AdminUtility/PlugIns/DaVinciPanels"
  )
  for _index in "${!_patchelf_paths[@]}"
  do
    _patchelf_paths[${_index}]="/opt/${_pkgname}/${_patchelf_paths[${_index}]}"
  done
  while IFS= read -r -d '' _file; do
    [[ -f "${_file}" && $(od -t x1 -N 4 "${_file}") == *"7f 45 4c 46"* ]] || continue
    # chrome-sandbox: patchelf cannot normalize its PT_NOTE segment, and it needs no rpath
    [[ "${_file##*/}" == "chrome-sandbox" ]] && continue
    patchelf --set-rpath "$(IFS=":"; echo "${_patchelf_paths[*]}:\$ORIGIN")" "${_file}"
  done < <(find "squashfs-root" -type f -size -32M -print0)

  while IFS= read -r -d '' _file; do
    sed -i "s|RESOLVE_INSTALL_LOCATION|/opt/${_pkgname}|g" "${_file}"
  done < <(find . -type f '(' -name "*.desktop" -o -name "*.directory" -o -name "*.directory" -o -name "*.menu" ')' -print0)

  rm squashfs-root/libs/libglib-2.0.so.0{,.*} \
     squashfs-root/libs/libgio-2.0.so.0{,.*} \
     squashfs-root/libs/libgmodule-2.0.so.0{,.*} \
     squashfs-root/libs/libgobject-2.0.so.0{,.*} \
     squashfs-root/libs/libc++.so.1{,.*} \
     squashfs-root/libs/libc++abi.so.1{,.*}
  ln -sfn "../BlackmagicRAWPlayer/BlackmagicRawAPI" "squashfs-root/bin/"
  ln -sf -t squashfs-root/libs/ \
    /usr/lib/lib{glib,gio,gmodule,gobject}-2.0.so.0 \
    /usr/lib/libgdk_pixbuf-2.0.so.0 \
    /usr/lib/lib{c++,c++abi}.so.1

  echo "StartupWMClass=resolve" >> "squashfs-root/share/DaVinciResolve.desktop"

  echo 'SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTRS{idVendor}=="096e", MODE="0666"' > "squashfs-root/share/etc/udev/rules.d/99-DavinciPanel.rules"

  # Fix desktop files
  sed -i 's#Exec=.*#Exec=davinci-control-panels-setup#' \
    "squashfs-root/share/DaVinciControlPanelsSetup.desktop"
  sed -i 's#Icon=.*#Icon=davinci-resolve#' \
    "squashfs-root/share/DaVinciResolve.desktop"
  sed -i 's#Icon=.*#Icon=davinci-resolve-panels-setup#' \
    "squashfs-root/share/DaVinciControlPanelsSetup.desktop"
  sed -i 's#Icon=.*#Icon=blackmagicraw-player#' \
    "squashfs-root/share/blackmagicraw-player.desktop"
  sed -i 's#Icon=.*#Icon=blackmagicraw-speedtest#' \
    "squashfs-root/share/blackmagicraw-speedtest.desktop"
}

package() {
  # Install binary launchers
  install -D -m0755 "${srcdir}/davinci-control-panels-setup.sh" \
    "${pkgdir}/usr/bin/davinci-control-panels-setup"
  ln -s "/opt/${_pkgname}/bin/resolve" "${pkgdir}/usr/bin/${pkgname}"
  # Install other files
  install -d -m0755 "${pkgdir}/opt/${_pkgname}"
  cp -rf squashfs-root/* "${pkgdir}/opt/${_pkgname}"

  # Distribute files into other directories
  pushd "${pkgdir}/opt/${_pkgname}"
  install -D -m0644 -t "${pkgdir}/opt/${_pkgname}/configs" \
    "share/default-config.dat" \
    "share/log-conf.xml"
  install -D -m0644 -t "${pkgdir}/opt/${_pkgname}/DolbyVision" \
    "share/default_cm_config.bin"

  # Once activated, the .license directory should not be touched, or the activation becomes invalidated.
  # These directories need to be writable by users, so tmpfiles changes the group to "davinci"
  install -d -m 2775 "${pkgdir}/opt/${_pkgname}/.license"
  install -d -m 2775 "${pkgdir}/opt/${_pkgname}/Extras"
  install -d -m 2775 "${pkgdir}/opt/${_pkgname}/easyDCP"
  install -d -m 2775 "${pkgdir}/opt/${_pkgname}/LUT"
  install -d -m 2775 "${pkgdir}/opt/${_pkgname}/Apple Immersive"
  install -d -m 2775 "${pkgdir}/opt/${_pkgname}/Apple Immersive/Calibration"
  install -d -m 2775 "${pkgdir}/opt/${_pkgname}/Immersive"
  install -d -m 2775 "${pkgdir}/opt/${_pkgname}/Fairlight"
  install -d -m 2775 "${pkgdir}/opt/${_pkgname}/logs"
  install -d -m 2775 "${pkgdir}/opt/${_pkgname}/configs"
  touch "${pkgdir}/opt/${_pkgname}/.license/.keep"
  install -d -m 0755 "${pkgdir}/var/BlackmagicDesign"
  install -d -m 2775 "${pkgdir}/var/BlackmagicDesign/DaVinci Resolve"

  install -D -m 0644 "${srcdir}/davinci-resolve.sysusers.conf" \
    "${pkgdir}/usr/lib/sysusers.d/${pkgname}.conf"
  install -D -m 0644 "${srcdir}/davinci-resolve.tmpfiles.conf" \
    "${pkgdir}/usr/lib/tmpfiles.d/${pkgname}.conf"
  install -D -m 0644 "${srcdir}/davinci-resolve.udev.rules" \
    "${pkgdir}/usr/lib/udev/rules.d/70-${pkgname}-hidraw.rules"

  # resolve, DaVinciPanelDaemon and the Fairlight page dlopen the panel APIs from hardcoded /usr/lib64 paths
  install -d -m 0755 "${pkgdir}/usr/lib"
  ln -s "/opt/${_pkgname}/libs/libDaVinciPanelAPI.so" "${pkgdir}/usr/lib/libDaVinciPanelAPI.so"
  ln -s "/opt/${_pkgname}/libs/libFairlightPanelAPI.so" "${pkgdir}/usr/lib/libFairlightPanelAPI.so"

  install -d -m 0755 "${pkgdir}/usr/OFX/Plugins"
  rm -rf "${pkgdir}/usr/OFX/Plugins/DaVinci Resolve Renderer.ofx.bundle"
  mv "share/DaVinci Resolve Renderer.ofx.bundle" \
    "${pkgdir}/usr/OFX/Plugins/DaVinci Resolve Renderer.ofx.bundle"

  # Install licenses
  install -d -m0755 "${pkgdir}/usr/share/licenses/${pkgname}"
  ln -sf "/opt/${_pkgname}/docs/License.html" "${pkgdir}/usr/share/licenses/${pkgname}"
  # Install Desktop files and menu
  install -D -m0644 -t "${pkgdir}/usr/share/applications" \
    "share/DaVinciResolve.desktop" \
    "share/DaVinciControlPanelsSetup.desktop" \
    "share/blackmagicraw-player.desktop" \
    "share/blackmagicraw-speedtest.desktop" \
    "share/DaVinciResolveCaptureLogs.desktop" \
    "share/DaVinciRemoteMonitoring.desktop"
  install -D -m 0644 -t "${pkgdir}/usr/share/desktop-directories" \
    "share/DaVinciResolve.directory"
  install -D -m0644 -t "${pkgdir}/etc/xdg/menus" \
    "share/DaVinciResolve.menu"
  # Install icons
  install -D -m0644 -t "${pkgdir}/usr/share/icons/hicolor/64x64/apps" \
    "graphics/DV_Resolve.png" \
    "graphics/DV_ResolveProj.png"
  install -D -m0644 "graphics/DV_Resolve.png" \
    "${pkgdir}/usr/share/icons/hicolor/128x128/apps/davinci-resolve.png"
  install -D -m0644 "graphics/DV_Panels.png" \
    "${pkgdir}/usr/share/icons/hicolor/128x128/apps/davinci-resolve-panels-setup.png"
  install -D -m0644 "graphics/blackmagicraw-player_256x256_apps.png" \
    "${pkgdir}/usr/share/icons/hicolor/256x256/apps/blackmagicraw-player.png"
  install -D -m0644 "graphics/blackmagicraw-speedtest_256x256_apps.png" \
    "${pkgdir}/usr/share/icons/hicolor/256x256/apps/blackmagicraw-speedtest.png"
  install -D -m 0644 "graphics/DV_ServerAccess.png" \
    "${pkgdir}/usr/share/icons/hicolor/64x64/apps/DV_ServerAccess.png"
  # Install mimetype context icons
  install -D -m 0644 "graphics/DV_ResolveBin.png" \
    "${pkgdir}/usr/share/icons/hicolor/64x64/mimetypes/application-x-resolvebin.png"
  install -D -m 0644 "graphics/DV_ResolveProj.png" \
    "${pkgdir}/usr/share/icons/hicolor/64x64/mimetypes/application-x-resolveproj.png"
  install -D -m 0644 "graphics/DV_ResolveTimeline.png" \
    "${pkgdir}/usr/share/icons/hicolor/64x64/mimetypes/application-x-resolvetimeline.png"
  install -D -m 0644 "graphics/DV_ServerAccess.png" \
    "${pkgdir}/usr/share/icons/hicolor/64x64/mimetypes/application-x-resolvedbkey.png"
  install -D -m 0644 "graphics/DV_TemplateBundle.png" \
    "${pkgdir}/usr/share/icons/hicolor/64x64/mimetypes/application-x-resolvetemplatebundle.png"
  install -D -m 0644 "graphics/application-x-braw-clip_48x48_mimetypes.png" \
    "${pkgdir}/usr/share/icons/hicolor/48x48/mimetypes/application-x-braw-clip.png"
  install -D -m 0644 "graphics/application-x-braw-clip_256x256_mimetypes.png" \
    "${pkgdir}/usr/share/icons/hicolor/256x256/mimetypes/application-x-braw-clip.png"
  install -D -m 0644 "graphics/application-x-braw-sidecar_48x48_mimetypes.png" \
    "${pkgdir}/usr/share/icons/hicolor/48x48/mimetypes/application-x-braw-sidecar.png"
  install -D -m 0644 "graphics/application-x-braw-sidecar_256x256_mimetypes.png" \
    "${pkgdir}/usr/share/icons/hicolor/256x256/mimetypes/application-x-braw-sidecar.png"
  # Install other files
  install -D -m 0644 -t "${pkgdir}/usr/share/mime/packages" \
    "share/resolve.xml" \
    "share/blackmagicraw.xml"
  install -D -m 0644 -t "${pkgdir}/usr/lib/udev/rules.d" \
    "share/etc/udev/rules.d"/{99-BlackmagicDevices.rules,99-ResolveKeyboardHID.rules,99-DavinciPanel.rules}
  popd
}
