# Maintainer: Zhifan Ye <littleye233@gmail.com>

pkgname=godotsteam-bin
pkgver=4.9.mp
pkgrel=1
pkgdesc="An ecosystem of tools for Godot Engine and Valve's Steam"
arch=('x86_64')
url="https://godotsteam.com/"
license=('MIT')
source=(
  "https://codeberg.org/godotsteam/godotsteam/releases/download/v4.9-mp/linux64-g422-s160-gs49-mp.zip"
  "com.godotsteam.editor.desktop"
  "godotsteam-editor.sh"
)
sha256sums=(
  '1837f29fb0d56be6410c7f83d05e96706546b9552bdff7c49a93938baa28d5c0'
  'd8460aa946338a56dc40838e1372cdd9bfc5ac43ceb2ea95b47ec48ff013893d'
  '93594eef079a2ec7f4534f567bc1e5f998cc91c2ae7fc8a4dc3b657515dcaab6'
)

package() {
  dstdir="$pkgdir/opt/godotsteam/$pkgver"
  install -d $dstdir
  
  install -Dm644 libsteam_api.so $dstdir/libsteam_api.so
  mv godotsteam.*.debug.template.linux.x86_64 \
    "$dstdir/godotsteam-debug-template"
  mv godotsteam.*.template.linux.x86_64 \
    "$dstdir/godotsteam-template"
  mv godotsteam.*.editor.linux.x86_64 \
    "$dstdir/godotsteam-editor"
  chmod 0755 $dstdir/*

  install -Dm755 godotsteam-editor.sh "$pkgdir/usr/bin/godotsteam-editor"

  install -Dm644 com.godotsteam.editor.desktop "$pkgdir/usr/share/applications/com.godotsteam.editor.desktop"
}
