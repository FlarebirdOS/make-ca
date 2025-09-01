pkgname=make-ca
pkgver=1.16.1
pkgrel=1
pkgdesc="The Grep package contains programs for searching through files"
arch=('x86_64')
url="https://github.com/lfs-book/make-ca"
license=(
    'MIT'
    'GPL-3.0-or-later'
)
depends=(
    'bash'
    'coreutils'
    'diffutils'
    'gawk'
    'grep'
    'openssl'
    'p11-kit'
    'sed'
)
source=(https://github.com/lfs-book/make-ca/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(98c7e6fded1938b972d0177b5d5e925d318be87f84ee9e4cad680656a8c29414)

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
