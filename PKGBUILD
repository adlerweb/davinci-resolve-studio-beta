# Contributor: Muflone http://www.muflone.com/contacts/english/
# Contributor: Alex S. <shantanna_at_hotmail_dot_com>
# Contributor: Jonathon Fernyhough <jonathon_at_manjaro_dot_org>
# Contributor: Florian Knodt <aur_at_adlerweb_dot_info>
# Contributor: d10n <david_at_bitinvert_dot_com>
# Contributor: zbrio <support_at_simplecomputing_dot_co_dot_uk>

# Hardware support is limited. Nvidia cards should work fine.
# If you're running a hybrid setup, try with primusrun/optirun.

# DaVinci_Resolve_Studio_${pkgver}_Linux.zip is downloaded automatically by
# blackmagic-download.sh, using Blackmagic's "Download only" option (no
# registration). To download it by hand instead, get it from
# https://www.blackmagicdesign.com/support/family/davinci-resolve-and-fusion
# and save it in the same directory as this PKGBUILD.
# Maintainers: ./update-latest.sh bumps pkgver/_downloadid to the latest release.

_pkgname=resolve
pkgname=davinci-resolve-studio
pkgver=21.2.1
pkgrel=2
_downloadid='17d8525146cd4ec882787510c5199859'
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
source=("DaVinci_Resolve_Studio_${pkgver}_Linux.zip::blackmagic://${_downloadid}"
        "blackmagic-download.sh"
        "davinci-control-panels-setup.sh"
        "davinci-resolve.sysusers.conf"
        "davinci-resolve.tmpfiles.conf"
        "davinci-resolve.udev.rules")
sha256sums=('e2c35f53e9987f9d5271da7c1d10ab4a4ff3693ad3f2b44476dee7474465b795'
            'e8c11efae21434a912aa216d5ceb787fcec3074b3fef63ff410ab98175a48b3d'
            'c8682e990bc1e51454798baecc662166117c5336aef7570b7f96e62a632e9ff0'
            '6adeb6949cb3c2dc80252eed5dbf79510edfb35e431883da325eb04d59ad5ed5'
            'fa25753831b854a9507d72fcd32acfa4d2e968a52ca19ce17b6abfbb9e77dbc0'
            '85a848ee5437c46da44a5c0a9395b4d2d845c6562214e85566649b65e80e06cc')
install="${pkgname}.install"
options=('!strip')
# Blackmagic only hands out short-lived signed URLs, so resolve one at download
# time. makepkg skips this when the zip is already in the build directory.
# makepkg splits DLAGENTS on spaces, so the build directory path can't have any.
DLAGENTS+=("blackmagic::/usr/bin/bash ${startdir}/blackmagic-download.sh %u %o")

# Linked into /usr/lib by package(): resolve, DaVinciPanelDaemon and the
# Fairlight page dlopen the panel APIs from hardcoded /usr/lib64 paths
_panel_apis=('libDaVinciPanelAPI.so' 'libFairlightPanelAPI.so')

prepare() {
  rm -rf squashfs-root  # Don't package old files from previous version builds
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

  # The vendor's RPATHs work as shipped: their $ORIGIN entries, plus the
  # DT_RPATH that libraries inherit from the program that loads them, find
  # everything. Only drop entries that point outside the installed tree:
  # build-host paths such as /var/lib/jenkins/..., which whoever owns them
  # could fill with libraries, and the cwd-relative "." and "./". That only
  # shortens an RPATH, so patchelf edits it in place.
  _rpath_re='\((RPATH|RUNPATH)\)[^[]*\[([^]]*)\]'
  # Chromium's sandbox only needs system libc/pthread, and patchelf cannot
  # rewrite its non-contiguous note sections. Keep its original RPATH.
  while IFS= read -r -d '' _file; do
    [[ -f "${_file}" && $(od -t x1 -N 4 "${_file}") == *"7f 45 4c 46"* ]] || continue
    # readelf only reads the headers; patchelf --print-rpath loads the whole
    # file, up to 1.4 GB. Assign first: errexit ignores a failure in a
    # condition.
    _dynamic="$(LC_ALL=C readelf -d "${_file}")"
    [[ "${_dynamic}" =~ ${_rpath_re} ]] || continue
    _tag="${BASH_REMATCH[1]}"
    _old_rpath="${BASH_REMATCH[2]}"
    # glibc ignores DT_RPATH when DT_RUNPATH is present; the match above
    # assumes a file has at most one of them
    if [[ "${_dynamic}" == *'(RPATH)'* && "${_dynamic}" == *'(RUNPATH)'* ]]; then
      error "%s has both DT_RPATH and DT_RUNPATH" "${_file#squashfs-root/}"
      return 1
    fi

    _new_rpath=""
    IFS=":" read -r -a _entries <<< "${_old_rpath}"
    for _entry in "${_entries[@]}"; do
      # Also keep the vendor's /xxx… padding: one 2006-byte name that no file
      # system allows, so it can never match, and dropping it would rewrite
      # bin/resolve for nothing
      if [[ "${_entry}" == '$ORIGIN'* || "${_entry}" == '${ORIGIN}'* ||
            "/${_entry}/" =~ /[^/]{256,}/ ]]; then
        _new_rpath+="${_new_rpath:+:}${_entry}"
      fi
    done
    if [[ "${_new_rpath}" == "${_old_rpath}" ]]; then
      continue
    elif [[ -z "${_new_rpath}" ]]; then
      patchelf --remove-rpath "${_file}"
    elif [[ "${_tag}" == RPATH ]]; then
      # Keep DT_RPATH: unlike DT_RUNPATH, the libraries a file loads inherit it
      patchelf --force-rpath --set-rpath "${_new_rpath}" "${_file}"
    else
      patchelf --set-rpath "${_new_rpath}" "${_file}"
    fi
  done < <(find "squashfs-root" -type f ! -name chrome-sandbox ! -name '*.dbg' -print0)
  # The panel APIs are loaded through the /usr/lib links from package(), where
  # $ORIGIN can't reach the panel framework's libraries next to them in libs/
  for _lib in "${_panel_apis[@]}"; do
    patchelf --set-rpath "/opt/${_pkgname}/libs" "squashfs-root/libs/${_lib}"
  done

  while IFS= read -r -d '' _file; do
    sed -i "s|RESOLVE_INSTALL_LOCATION|/opt/${_pkgname}|g" "${_file}"
  done < <(find . -type f '(' -name "*.desktop" -o -name "*.directory" -o -name "*.menu" ')' -print0)

  rm squashfs-root/libs/libglib-2.0.so.0{,.*} \
     squashfs-root/libs/libgio-2.0.so.0{,.*} \
     squashfs-root/libs/libgmodule-2.0.so.0{,.*} \
     squashfs-root/libs/libgobject-2.0.so.0{,.*} \
     squashfs-root/libs/libc++.so.1{,.*} \
     squashfs-root/libs/libc++abi.so.1{,.*}
  ln -sfn "../BlackmagicRAWPlayer/BlackmagicRawAPI" "squashfs-root/bin/"
  # The Onboarding QML plugins look for Qt in Onboarding/lib, as laid out by
  # the vendor's Qt build. Resolve's Qt is in libs/.
  ln -sfn ../libs squashfs-root/Onboarding/lib
  ln -sf -t squashfs-root/libs/ \
    /usr/lib/lib{glib,gio,gmodule,gobject}-2.0.so.0 \
    /usr/lib/libgdk_pixbuf-2.0.so.0 \
    /usr/lib/lib{c++,c++abi}.so.1

  echo "StartupWMClass=resolve" >> "squashfs-root/share/DaVinciResolve.desktop"
  echo "StartupWMClass=DaVinci Control Panels Setup" >> "squashfs-root/share/DaVinciControlPanelsSetup.desktop"

  echo 'SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTRS{idVendor}=="096e", MODE="0666"' > "squashfs-root/share/etc/udev/rules.d/99-DavinciPanel.rules"

  # Fix desktop files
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

  install -d -m 0755 "${pkgdir}/usr/lib"
  for _lib in "${_panel_apis[@]}"; do
    ln -s "/opt/${_pkgname}/libs/${_lib}" "${pkgdir}/usr/lib/${_lib}"
  done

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
