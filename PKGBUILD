pkgname=soundtouch
pkgver=2.4.0
pkgrel=1
pkgdesc="An audio processing library"
arch=('x86_64')
url="https://www.surina.net/soundtouch"
license=('LGPL-2.1-or-later')
depends=('gcc-libs')
source=(https://www.surina.net/${pkgname}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(3dda3c9ab1e287f15028c010a66ab7145fa855dfa62763538f341e70b4d10abd)

prepare() {
    cd ${pkgname}

    ./bootstrap
}

build() {
    cd ${pkgname}

    local configure_args=(
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        --enable-openmp
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}

