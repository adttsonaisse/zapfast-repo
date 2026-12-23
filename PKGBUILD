# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
pkgname=zapfast-bin
pkgver=0.22.2
pkgrel=1
pkgdesc='Fast native WhatsApp client built with Rust and egui'
arch=('x86_64')
url='https://zapfast.rocks'
license=('MIT' 'GPL-2.0-only')
depends=(
  'alsa-lib'
  'libpipewire'
  'libglvnd'
  'libxkbcommon'
  'libxkbcommon-x11'
  'wayland'
  'libx11'
  'libxcb'
  'libxcursor'
  'libxi'
  'libxrandr'
)
optdepends=(
  'org.freedesktop.secrets: archive encryption key storage'
  'noto-fonts-emoji: colour emoji in messages and reactions'
  'xdg-desktop-portal: the file picker for attachments'
)
provides=('zapfast' 'fastsapp')
conflicts=('zapfast' 'zapfast-git' 'fastsapp' 'fastsapp-bin' 'fastsapp-git')
replaces=('fastsapp-bin')
options=('!debug' '!strip')
source=(
  "zapfast-v${pkgver}-x86_64-unknown-linux-gnu.tar.gz::https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-x86_64-unknown-linux-gnu.tar.gz"
)
sha256sums=(
  '183b5caadbf78bb883ef1d04383a4365fb991dcf29748a6b37cffd3c98fef740'
)

package() {
  local dir="${srcdir}/zapfast-v${pkgver}-x86_64-unknown-linux-gnu"
  install -Dm755 "${dir}/zapfast" "${pkgdir}/usr/bin/zapfast"
  install -Dm644 "${dir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 "${dir}/THIRD-PARTY-NOTICES.md" "${pkgdir}/usr/share/licenses/${pkgname}/THIRD-PARTY-NOTICES.md"
  install -Dm644 "${dir}/README.md" "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 "${dir}/packaging/applications/zapfast.desktop" "${pkgdir}/usr/share/applications/zapfast.desktop"
  install -Dm644 "${dir}/packaging/icons/zapfast.svg" "${pkgdir}/usr/share/icons/hicolor/scalable/apps/zapfast.svg"
  if [[ -f "${dir}/contrib/omarchy/zapfast.json.tpl" ]]; then
    install -Dm644 "${dir}/contrib/omarchy/zapfast.json.tpl" "${pkgdir}/usr/share/zapfast/omarchy/zapfast.json.tpl"
    install -Dm755 "${dir}/contrib/omarchy/zapfast-theme" "${pkgdir}/usr/share/zapfast/omarchy/zapfast-theme"
  fi
}
