pkgname=libraw
pkgver=0.21.4
pkgrel=1
pkgdesc="A library for reading RAW files obtained from digital photo cameras (CRW/CR2, NEF, RAF, DNG, and others)"
arch=('x86_64')
url="https://www.libraw.org"
license=(
    'CDDL-1.0'
    'LGPL-2.1-only'
)
depends=(
    'gcc-libs'
    'glibc'
    'jasper'
    'lcms2'
    'libjpeg-turbo'
    'zlib'
)
makedepends=(git)
source=(git+ssh://git@github.com/LibRaw/LibRaw#tag=${pkgver})
sha256sums=(fe87603708b7ca52a0278d1ed55610afea26ddd8b6e4fb813811bff158bfd105)

prepare() {
    cd LibRaw

    autoreconf -vi
}

build() {
    cd LibRaw

    local configure_args=(
        --enable-jpeg
        --enable-jasper
        --enable-lcms
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd LibRaw

    make DESTDIR=${pkgdir} install
}
