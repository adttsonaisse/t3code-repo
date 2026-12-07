# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi upstream. Tidak memakai debtap dan tidak build dari source.

pkgname=t3code-bin
pkgver=0.1.14
pkgrel=1
pkgdesc='Desktop control surface for local coding agents (repack dari .deb resmi T3 Code)'
arch=('x86_64')
url='https://github.com/pingdotgg/t3code'
license=('MIT')
provides=('t3code')
conflicts=('t3code')
depends=(
  'alsa-lib'
  'at-spi2-core'
  'gtk3'
  'hicolor-icon-theme'
  'libnotify'
  'libsecret'
  'libxss'
  'libxtst'
  'mesa'
  'nss'
  'util-linux-libs'
  'xdg-utils'
)
optdepends=(
  'git: integrasi Git dan worktree untuk agent'
  'libappindicator-gtk3: dukungan ikon system tray'
)
options=('!strip' '!debug')
noextract=("T3-Code-${pkgver}-amd64.deb")
source=(
  "T3-Code-${pkgver}-amd64.deb::https://github.com/pingdotgg/t3code/releases/download/v${pkgver}/T3-Code-${pkgver}-amd64.deb"
  "${pkgname}-${pkgver}-LICENSE::https://raw.githubusercontent.com/pingdotgg/t3code/v${pkgver}/LICENSE"
)
sha256sums=(
  '36bb7ef8ebfc46c6fb660dd732a93923302b1c1bc7378d78c141bc0a3bba3b03'
  '935d8f2af0c703f9c39517ee57cc4930b19d02d533be930b63f0e82f93614b43'
)

_deb="T3-Code-${pkgver}-amd64.deb"

prepare() {
  cd "$srcdir"

  # File .deb adalah arsip ar. Keluarkan control.tar.* dan data.tar.*
  bsdtar -xf "$_deb"
}

package() {
  cd "$srcdir"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Isi data.tar.* langsung dipindahkan ke pkgdir
  bsdtar -xf data.tar.* -C "$pkgdir"

  # Semua direktori bisa dibaca/dilalui
  find "$pkgdir" -type d -exec chmod 755 {} +

  # File yang di .deb memang ber-execute bit: pertahankan execute bit-nya
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +

  # Shared library & native Node addon ikut perlu +x supaya dlopen bekerja
  find "$pkgdir" -type f \( -name '*.so' -o -name '*.so.*' -o -name '*.node' \) -exec chmod a+x {} +

  # .desktop dan aset data tidak boleh executable
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.png' -o -name '*.svg' -o -name '*.json' -o -name '*.ico' -o -name '*.html' -o -name '*.dat' -o -name '*.pak' -o -name '*.yml' -o -name '*.txt' -o -name '*.xml' \) -exec chmod 644 {} +

  # Hilangkan write bit untuk group/other pada non-symlink
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Arch Linux mendukung unprivileged user namespaces secara default,
  # jadi chrome-sandbox cukup 0755 (tanpa SUID).
  find "$pkgdir/opt" -maxdepth 2 -type f -name 'chrome-sandbox' -exec chmod 755 {} + 2>/dev/null || true

  # Entry point di /usr/bin wajib executable
  if [[ -d "$pkgdir/usr/bin" ]]; then
    find "$pkgdir/usr/bin" -type f -exec chmod 755 {} +
  fi

  # .deb electron-builder tidak menyertakan /usr/bin/t3code di data.tar.*.
  # Deteksi path binary dari .desktop, lalu fallback ke /opt/**/t3code.
  local exec_path=""
  local desktop
  desktop=$(find "$pkgdir/usr/share/applications" -maxdepth 1 -name '*.desktop' -print -quit 2>/dev/null || true)
  if [[ -n "$desktop" ]]; then
    exec_path=$(sed -n 's/^Exec=//p' "$desktop" | head -n1 | sed -E 's/^"([^"]+)".*/\1/; s/^([^ ]+).*/\1/')
  fi
  if [[ -z "$exec_path" || ! -e "$pkgdir$exec_path" ]]; then
    local found_bin
    found_bin=$(find "$pkgdir/opt" -maxdepth 2 -type f -name 't3code' -print -quit 2>/dev/null || true)
    if [[ -n "$found_bin" ]]; then
      exec_path="${found_bin#"$pkgdir"}"
    fi
  fi

  if [[ -z "$exec_path" || ! -e "$pkgdir$exec_path" ]]; then
    echo 'Binary t3code tidak ditemukan di dalam paket' >&2
    return 1
  fi

  chmod 755 "$pkgdir$exec_path"
  mkdir -p "$pkgdir/usr/bin"
  ln -sfn "$exec_path" "$pkgdir/usr/bin/t3code"

  # Pasang lisensi MIT upstream
  install -Dm644 "${pkgname}-${pkgver}-LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
