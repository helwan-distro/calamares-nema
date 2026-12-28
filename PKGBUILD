
# Maintainer: Saeed Badreldin
pkgname=hel-calamares-config-lts
_destname1="/etc"
pkgver=1.0
pkgrel=1
pkgdesc="calamares for Helwan Linux"
arch=('any')
url="https://github.com/helwan-distro/calamares-nema"
makedepends=('git')
depends=()
conflicts=()
provides=("${pkgname}")
options=(!strip !emptydirs)
source=("${pkgname}::git+${url}.git")
sha256sums=('SKIP')

package() {
    install -dm755 "${pkgdir}${_destname1}"
    cp -r "${srcdir}/${pkgname}${_destname1}"/* "${pkgdir}${_destname1}"
}

